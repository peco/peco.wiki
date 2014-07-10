## Migemo

```sh
$ go get github.com/peco/migemogrep
```

Add part of below into your `config.json`

```json
{
    "CustomMatcher": {
        "Migemo": [
            "migemogrep",
            "$QUERY"
        ]
    }
}
```
