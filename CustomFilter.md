## Migemo

See the [README for migemogrep](https://github.com/peco/migemogrep/blob/master/README.md) on how to get the binary releases (including homebrew)

Or, if like to live on the bleeding edge:

```sh
$ go get github.com/peco/migemogrep
```

Add part of below into your `config.json`

```json
{
    "CustomFilter": {
        "Migemo": {
            "Cmd": "migemogrep"
        }
    }
}
```

Optionally, you may add "Args" and "BufferThreshold" parameters:

```json
{
    "CustomFilter": {
        "Migemo": {
            "Cmd": "migemogrep",
            "Args": [ "$QUERY" ],
            "BufferThreshold": 20
        }
    }
}
```

If you do not provide an "Args" parameter, the default is `[ "$QUERY" ]`. If you do not provide a BufferThreshold parameter, the default is `100`

## Migemo / Word / helm-like negate match

See the [pgrepper](https://github.com/rubikitch/pgrepper/) .