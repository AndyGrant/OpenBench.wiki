OpenBench contains three types of configuration .json files. Each type is explained below, and examples are present in the repo for reference. Any changes made to these files requires the server to be restarted. OpenBench will attempt to verify the configuration files on startup, and should exit with error messages in the event of a clearly incorrect configuration.

### Primary Configuration: `Config/config.json`

The primary configuration file handles enabling books, engines, basic settings, as well as the client-server auto-updating relationship. Below is a minimal configuration file example, with commentary to follow.

```json
{
    "client_version"  : 22,
    "client_repo_url" : "https://github.com/AndyGrant/OpenBench",
    "client_repo_ref" : "master",

    "use_cross_approval"          : false,
    "require_login_to_view"       : false,
    "require_manual_registration" : false,

    "books" : [
        "Pohl.epd",
        "UHO_4060_v2.epd"
    ],

    "engines" : [
        "Ethereal"
    ]
}
```

The first three fields, `client_version`, `client_repo_url`, `client_repo_ref`, are used to control the source code version used by any workers. Put simply, the server will tell the client that it needs to be using `client_version`. If the client does not have the correct version, then it will redownload the source code. It will do this by looking at the provided `client_repo_ref`, in the `client_repo_url`. Refs can be branch names, tags, or commit shas. It would not be a great idea to run your server, using `AndyGrant/OpenBench` and `master`. This is because when I push a change, you'll need to update your server. By forking the project, or using a commit sha as the `client_repo_ref`, you can ensure a stable platform.

The next three fields are quick settings:
|Name|Type|Description|
|-|-|-|
| `use_cross_approval` | bool | Requires another user to approve tests, similar to Fishtest, when set to true. Superusers are exempt. |
| `require_login_to_view` | bool | Requires a login to view any page other than the login page. Useful for private instances. |
| `require_manual_registration` | bool | Disables the Register page, requiring it to be done manually through the database. |

Next we have a very simple list of books. Each entry here is expected to have a matching json configuration file. In my example, we expect that `Books/Pohl.epd` exists, and that `Books/UHO_4060_v2.epd` exists. On startup, the server will read the corresponding file, and check for errors. 

Lastly, we have a very simple list of engines. This behaves in the exact same way as the list of books. We expect to find `Engines/Ethereal.json`, for the example config above. The server will attempt to validate the config, and exit with error messages if there are issues.

### Engine Configuration: `Engines/<engine>.json`

### Book Configuration: `Books/<book>.json`

Book configurations are by far the most simple. Each opening book will have its own `Books/<book>.json` file. To enable the book, you'll simply include the name of the book in the primary congfiguration file (`Config/config.json`). Below is an example. 

```json
{
    "sha"     : "6bf81e1ada6a3306bbc8356f7bca1e2984a2828d658799992d5443b7179c934d",
    "source"  : "https://raw.githubusercontent.com/AndyGrant/openbench-books/master/3moves_FRC.epd.zip"
}
```

The books can be hosted anywhere on the internet, although all examples present in this repo are hosted on `AndyGrant/openbench-books`. Github is recommended, however, as other hosting platforms have not been tested. The sha is obtained through the following example process. 

```python
>>> import hashlib
>>> with open('3moves_FRC.epd') as fin:
...   content = fin.read().encode('utf-8')
...   print (hashlib.sha256(content).hexdigest())
...
6bf81e1ada6a3306bbc8356f7bca1e2984a2828d658799992d5443b7179c934d
```

Lastly, it is important that the books be stored in .zip format, as workers expect this. Books can be either PGN or EPD. Additionally, any book containing the case-insensitive text `FRC` or `960` is assumed to be a Fischer-Random book. Double-Fischer random books are still considered Fischer-Random when it comes to Cutechess.
