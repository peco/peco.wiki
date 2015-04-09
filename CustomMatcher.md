**THIS IS DEPRECATED AS OF peco v0.3.0. Please see CustomFilter instead**



## Migemo

See the [README for migemogrep](https://github.com/peco/migemogrep/blob/master/README.md) on how to get the binary releases (including homebrew)

Or, if like to live on the bleeding edge:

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
