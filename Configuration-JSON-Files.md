OpenBench contains three types of configuration .json files. Each type is explained below, and examples are present in the repo for reference. Any changes made to these files requires the server to be restarted. OpenBench will attempt to verify the configuration files on startup, and should exit with error messages in the event of a clearly incorrect configuration.

### Primary Configuration: `Config/config.json`

### Engine Configuration: `Engines/<engine>.json`

### Book Configuration: `Books/<book>.json`

Book configurations are by far the most simple. Each opening book will have its own `Books/<book>.json` file. To enable the book, you'll simply include the name of the book in the primary congfiguration file (`Config/config.json`). Below is an example. 

```
{
    "sha"     : "6bf81e1ada6a3306bbc8356f7bca1e2984a2828d658799992d5443b7179c934d",
    "source"  : "https://raw.githubusercontent.com/AndyGrant/openbench-books/master/3moves_FRC.epd.zip"
}
```

The books can be hosted anywhere on the internet, although all examples present in this repo are hosted on `AndyGrant/openbench-books`. To sha is obtained through the following example process. 

```
>>> import hashlib
>>> with open('3moves_FRC.epd') as fin:
...   content = fin.read().encode('utf-8')
...   print (hashlib.sha256(content).hexdigest())
...
6bf81e1ada6a3306bbc8356f7bca1e2984a2828d658799992d5443b7179c934d
```

Lastly, it is important that the books be stored in .zip format, as workers expect this. Additionally, any book containing the case-insenative text `FRC` or `960` is assumed to be a Fischer-Random book. Double-Fischer random books are still considered Fischer-Random when it comes to Cutechess.
