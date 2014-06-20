## pecodoc = ghq + godoc + peco on zsh

requires [ghq](https://github.com/motemen/ghq)

```zsh
function peco-godoc() {
    local selected_dir=$(ghq list --full-path | peco --query "$LBUFFER")
    if [ -n "$selected_dir" ]; then
        if [ ! -n "$PAGER" ]; then
           PAGER=less
        fi
        BUFFER="godoc ${selected_dir} | $PAGER"
        zle accept-line
    fi
    zle clear-screen
}
zle -N peco-godoc
bindkey '^g' peco-godoc # map to whatever key you like
```

## pecrant = vagrant global-status + peco

http://gongo.hatenablog.com/entry/2014/06/19/232538
