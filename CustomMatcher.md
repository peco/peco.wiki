## C/Migemo

```sh
$ go get github.com/koron/gomigemo/cmd/migemogrep
```

Add part of below into your `config.json`

```json
{
    "CustomMatcher": {
        "C/Migemo": [
            "migemogrep",
            "$QUERY"
        ]
    }
}
```
