## Basic Requirements

In order for many engines to operate under a shared framework, each engine must have uniform compliance in a small number of aspects. OpenBench supports engines that are developed in public repositories in Github, as well as engines developed in singular private repositories in Github. Due to the differing nature of public vs private, the requirements vary slightly been the two possible configurations. We will outline the broad strokes here, and then specify some nuance in the sections below.

Every test on OpenBench will pass a ``Threads=`` and a ``Hash=`` option to the engines. This is necessary for the Client's who receive the tests to know how many concurrent games he may run at a time, given the limitations of his system. As such, all engines on OpenBench should support the Thread and Hash options via the UCI interface, even if the engine only supports one thread, your engine may report ``option name Threads type spin default 1 min 1 max 1``. Likewise for Hash, if the value were to be fixed for whatever reason. This applies to both Public and Private engines.

Engines on OpenBench will be "benched", before each workload begins. A bench refers to running low depth searches, on an assortment of positions, and then reporting the final number of nodes searched, as well as the nodes searched per second. The way that the bench command is invoked varies between Public and Private engines, and is explained later in this document. It is important that, by default, your engine only uses 1 search thread. It is also optimal to have the default hash be a small number, to get more accurate measurements. 

The output of your engine is parsed in the function ``parse_bench_output(stream)``, in Client.py. For simplicity, an output of this format will be parsed correctly, ``4712710 nodes 1323423 nps``. However, you may take a look at the function if you wish to produce a different output. This output must be produced to stdout, and not stderr, preferably as the final output from the engine. This benchmark must be repeatable, across multiple runs, on machines of all kinds. 

Your engine must exit nicely when closed by error, by Cutechess, by python, or by any other means. This can be verified by checking for hanging processes. Generally, this is achieved by making sure the engine exits if the stdin pipe closes at any point. Often times, machines connected to OpenBench instances are not monitored, and the creation of zombie processes is detrimental. 

## Public Engines:

When executing the bench for a public engine, the Client will invoke ``./engine bench`` from the command line. There is an expectation that your engine will exit after the bench has finished, and after the final nodes and nps values have been reported. If you run the Client with 32 threads, then 32 copies of your engine will have benches executed simultaneously.

In order to obtain binary files of engines, a Client will pull the source code from github, and attempt to compile it. This is aided by the configuration file of the engine, which will contain fields like listed below. The ``path`` value refers to the location in the project structure of the Makefile. Make is used as the universal build tool, even if your project would not otherwise be built by Make. The ``compilers`` value is a list of compilers, with optional version requirements, that are sufficient for building the engine. Lastly, the ``cpuflags`` value is a list of instruction sets that are necessary to build the engine. Typically, this list only contains ``"POPCNT"``, but can contain more if desired. For example, in the below config, this engine requires AVX2 support, and as a result, machines without support will not be asked to build this engine.

```
    "build" : {
        "path"      : "build",
        "compilers" : ["g++>=9.0.0", "clang++>=14.0.0"],
        "cpuflags"  : ["AVX2", "FMA", "POPCNT"]
    },
```

Your makefile must have a few arguments in order to be successful. Firstly, you must support ``CXX=`` for setting the compiler for C++ engines. For all other engines, ``CC=`` must be supported. Additionally, ``EXE=`` must be supported to control the final binary file name. The trailing .exe is optional for Windows systems.

If your engine supports NNUE, the Network must be embedded into the engine at compile time. The Client will have downloaded and saved the Network file before hand, and will add ``EVALFILE=/path/to/network`` as a final argument. Failure to adhere to all of these requirements will likely prevent your engine from running on an OpenBench framework.

## Private Engines

When executing the bench for a private engine that uses Neural Networks, the Client will invoke ``./engine "setoption name EvalFile value /path/to/file" "bench" "quit"`` from the command line. If the engine is not using a Neural Network via OpenBench, then the command will be the same as it was for public engines. Again, there is an expectation that your engine will quit after the final nodes and nps values have been reported. 

The process by which a Client will obtain the engine binaries is significantly more complicated for Private engines. The main process is that the repository will have workflows that run, which create static binaries of the engine. The OpenBench server will check for the existance of these artifacts before starting a test. The OpenBench Client will determine which of the binaries it needs, and then download it. This process is broken into three steps.

### Client Requirements

All Clients must have a ``credentials.engine-name`` file in the same directory as ``Client.py``, if they are to be given a workload for any particular private engine. This file will contain a Github Personal Access Token, granting rights to read repository meta-data and actions. This is best done with a fine-grained token. On startup, the Client will ask the Server for a list of private engines. The Client will then report whether it was able to find tokens for each engine. If the Client did not find a token, it will not request a workload for the engine.

### Server Requirements

Simiarly, the Server must have a ``credentials.engine-name`` file in the root directory (alongside ``manage.py``). This token must have read access to repository meta-data, as well as read & write access to actions. When creating a test, the server will check to see if a workflow has been executed on each branch, producing binaries files that can be downloaded by the Client. The server will put the test in an "awaiting" state, and check for those artifacts periodically. 

### Repository Requirements

The repository must contain an ``openbench.yml`` workflow. This workflow will produce an assortment of binaries. At the time of writing this, there are up to 12 possible binaries that can be desired. All binaries for a given operating system must be present. The binaries are a combination of the following: ``windows/linux/darwin``, ``avx2/avx512``, ``popcnt/pext``. Below is an example portion of the config file, for an engine that is intended to run only on Linux systems. The Server will check for the existence of each of these artifacts, as mentioned above.

```
    "build" : {
        "artifacts" : [
            "linux-avx2-popcnt",   "linux-avx2-pext",
            "linux-avx512-popcnt", "linux-avx512-pext"
        ]
    },
```

Ideally, these workflows will run whenever a commit is pushed, but this is not a requirement. For ease of use, the following is a sample workflow, which produces the desired binaries, for a hypothetical private version of Ethereal. We note that the Neural Network is not embedded here. This is to avoid massively inflating the size of the binaries. Lastly, we note that the sha of the commit is included in the binary name. The ultimate format is ``sha-osplatform-avx2_or_avx512-popcnt_or_pext``

```
name: OpenBench Build
on:
  push:
  workflow_dispatch:

jobs:
  build_and_archive:
    name: Build and Archive
    strategy:
      matrix:
        os: [ubuntu-latest]
        nnue_flags: [avx2, avx512]
        cpu_flags: [popcnt, pext]

    runs-on: ${{ matrix.os }}
    steps:
    - name: Setup Linux GCC ${{ matrix.version }}
      uses: egor-tensin/setup-gcc@v1
      with:
        version: 11
        platform: x86
    - name: Clone Ethereal
      uses: actions/checkout@v3
    - name: Build Ethereal ${{ matrix.flags }}
      run: make EVALFILE=none CC=gcc static=1 ${{ matrix.nnue_flags }}=1 ${{ matrix.cpu_flags }}=1
    - name: Archive ${{ matrix.nnue_flags }}-${{ matrix.cpu_flags }}
      uses: actions/upload-artifact@v3
      with:
        name: ${{ github.sha }}-linux-${{ matrix.nnue_flags }}-${{ matrix.cpu_flags }}
        path: ethereal
```

## Configuration JSON
