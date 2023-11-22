OpenBench contains three types of configuration .json files. Each type is explained below, and examples are present in the repo for reference. Any changes made to these files requires the server to be restarted. OpenBench will attempt to verify the configuration files on startup, and should exit with error messages in the event of a clearly incorrect configuration.

### Primary Configuration: `Config/config.json`

### Engine Configuration: `Engines/<engine>.json`

### Book Configuration: `Books/<book>.json`