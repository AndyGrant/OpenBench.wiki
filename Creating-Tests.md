The `Create Test` button on the OpenBench sidebar can be used to create SPRT tests, as well as to play a fixed number of games between two engines. The test creation page has 6 subsections of fields to fill out. The vast majority of this form will be prefilled, if your instance and engine are configured optimally. Below, each subsection will be explained in detail.

### Engines

In this field we see four fields: `Dev Engine`, `Dev Source`, `Base Engine`, and `Base Source`. Throughout the entire testing process, we will commonly refer to the two versions of the engines as `Dev` and `Base`. Typically, `Dev` refers to the speculative changes you want to test, and `Base` refers to the current known best, typically `master` or `main`.

From the drop down menu, you may select the `Engine` for both `Dev` and `Base`. The list of engines that appear is determined by the configuration files in `/Engines/`. To read about adding a new engine, [refer to the documentation here](https://github.com/AndyGrant/OpenBench/wiki/Configuring-New-Engines). Selecting the correct engine here is critical, as the configuration associated with the selected engine contains information needed to successfully build, and possibly even execute the engine. 

Additionally, you must fill out the `Source` field for each engine. This will be the location of a repository on Github. This can be a private repository, if the engine you are using has been configured as such. 

**Note:** The Engine fields will auto-populate to the default engine for any given user. That can be set in the Profile page, located on the OpenBench sidebar. When doing this, you may also specify a default repository for the engine. If no repository is provided, the form will auto-fill using the source specified in the engine's configuration file.

### Engine Settings

There are two sections of fields, one for `Dev` and one for `Base`. The `Branch` field can be used to provide the Github branch you would like to use. This can also be a Github tag, and a full-length commit sha. If OpenBench fails to locate the branch / tag / sha that you provided, it will notify you after attempting to create the test. **Note:** The Base Branch will auto-fill based on the engine configuration. Typically to `master`, or `main`.

Next is the `Bench` field. This defaults to `"Autofill"`. If left untouched, OpenBench will attempt to parse the most recent commit message on each branch, to determine the bench. There are a number of accepted formats, but a simple one is:  `bench 1234567`. For ease of use, it is advised to always commit bench values.

Next is the `Network` field. This will contain a dropdown list of all of the Networks uploaded to the framework for a specific engine. You may select from any, but be aware of whether the branch you selected is able to use the network you selected. **Note:** The Network will default to the current "default Network" for the engine. This can be seen, and selected, in the Networks page, found on the OpenBench sidebar.

Next is the `Options` field. These values are generally auto-filled, using the test mode buttons, which are defined in the engine configuration. It is advised to save commonly used configurations. **Note:** By default, these fields will attempt to populate with the `STC` settings for an engine. It is required that `Threads=` and `Hash=` are present in the engine options.

Lastly, we have the `Time` field. A number of formats are supported. They are described below...

| Type | Format | Description |
| - | - | - |
| Fischer | `10.0+0.10` | Base time in seconds, + (optional) increment in seconds |
| Cyclic | `40/10.0 + 1.0` | Moves per time addition, size of time addition, + (optional) increment in seconds |
| Fixed Depth | `D=10` | Fixed depth searches, with infinite time |
| Fixed Nodes | `N=10000` | Fixed node searches, with infinite time |
| Fixed MoveTime| `MT=1000` | Search for exact amount of time, for each move. An overhead is provided |