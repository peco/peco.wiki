## C/Migemo

```sh
$ git clone https://github.com/mattn/peco-cmigemo
$ cd peco-cmigemo
$ go build
$ cp -r /path/to/cmigemo/dict/utf-8.d dict
```

Add part of below into your `config.json`

```json
{
    "CustomMatcher": {
        "C/Migemo": [
            "/path/to/peco-cmigemo/peco-cmigemo",
            "$QUERY"
        ]
    }
}
```
