# C/Migemo CustoMatcher

A custom matcher for migemo, courtesy of @mattn

### peco-cmigemo.go

```go
package main

import (
    "bufio"
    "fmt"
    "os"
    "os/exec"
    "regexp"
    "strings"
)

func main() {
    if len(os.Args) != 2 {
        os.Exit(1)
    }

    cmd := exec.Command("cmigemo", "-d", "c:/dev/peco-cmigemo/dict/migemo-dict", "-w", os.Args[1])
    b, err := cmd.Output()
    if err != nil {
        os.Exit(1)
    }
    re, err := regexp.Compile(strings.TrimSpace(string(b)))
    if err != nil {
        os.Exit(1)
    }
    buf := bufio.NewReader(os.Stdin)
    for {
        b, _, err := buf.ReadLine()
        if err != nil {
            break
        }
        line := string(b)
        if re.MatchString(line) {
            fmt.Println(line)
        }
    }
}
```

### config.json

```json
{
    "CustomMatcher": {
        "C/Migemo": [
            "c:/dev/peco-cmigemo/peco-cmigemo.exe",
            "$QUERY"
        ]
    }
}
```