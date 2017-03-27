## pecoghq = ghq + peco (miyagawa)

This version shortens the displayed path so that stuff like your username doesn't repeat (e.g. /Users/lestrrat/.../src/github.com/somebody/foobar will match my "lestrrat" username when it's not the github username it's matching:

```
# feed this result into cd via zsh or whatever
ghq list -p | perl -nlpe 's[.*src/(.*)][$1\0$_]' | peco --null
```

## pecodoc = ghq + godoc + peco on zsh

requires [ghq](https://github.com/motemen/ghq)

```sh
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

## pecodoc (minus ghq)

http://d.hatena.ne.jp/syohex/20140620/1403257070

## pecrant = vagrant global-status + peco

http://gongo.hatenablog.com/entry/2014/06/19/232538

## pcd = directory changer on windows

```dosbatch
@echo off

if "%1" equ "add" (
  if "%2" neq "" (
    echo %2 >> "%USERPROFILE%\.peco-cd"
    goto end
  )
  goto usage
)
if "%1" equ "edit" (
  goto edit
)
if "%1" neq "" (
  goto usage
)
goto query

:usage
echo %0 [add PATH ^| edit]
goto end

:edit
if "%EDITOR%" neq "" (
  "%EDITOR%" "%USERPROFILE%\.peco-cd"
  goto end
)
notepad "%USERPROFILE%\.peco-cd"
goto end

:query
rem NOTE:
rem
rem If you have a problem caused by character-set, modify below part like:
rem   'type ^"%USERPROFILE%\.peco-cd^" ^| iconv -f char -t utf-8 ^| peco'
rem
for /f %%i in ('type ^"%USERPROFILE%\.peco-cd^" ^| peco') do (
  cd /d %%i
  break
)

:end
```

## phq = peco + ghq on windows

```dosbatch
@echo off

for /f %%i in ('ghq list -p ^| peco') do (
  cd /d %%i
  break
)
```

## pfeed = feed reader using peco on windows

```perl
@echo off

for /f %%i in ('more +8 %~f0 ^| perl -S - ^| peco --null') do (
  start %%i
  break
)
exit /b 0
use strict;
use warnings;

use XML::Feed;
use YAML::Syck;

my $feed = XML::Feed->parse(URI->new('http://qiita.com/tags/go/feed'))
  or die XML::Feed->errstr;
for my $entry ($feed->entries) {
  print $entry->title . "\0" . $entry->link . "\n";
}
```

## jump to gem directory managed by bundler

bundler_gems command

```ruby
#!/bin/env ruby
# -*- encoding: utf-8 -*-

require 'bundler'

Bundler.load.specs.sort_by { |s| s.name }.each do |s|
  puts s.full_gem_path
end
```

```sh
cd $(bundler_gems | peco)
```

## writeback result to prompt (with zle)
```sh
function peco_and_writeback() {
    BUFFER=$($LBUFFER | peco)
    CURSOR=$#BUFFER
    zle -R -c
}
zle -N peco_and_writeback
bindkey '^K' peco_and_writeback
```

## perl local::lib (cpanm/carton) doc viewer

[by cho45](http://twitter.com/cho45/status/480993578760417281)

```
perldoc $(ls local/lib/perl5/**/*.pm | peco)
```

## perldoc browser

[by jhthorsen](https://github.com/jhthorsen/snippets/blob/master/perl/perldocbrowser)

```
perldoc $(perl -MFile::Find -E'for my $d (grep{/\w/}@INC){find sub{$File::Find::name=~/$d\/?(.*)\.(?:pod|pm)$/&&say $1=~s!/!::!gr},$d;}'|peco)
```

## zsh auto-complete from history (ctrl+R)

* https://gist.github.com/anonymous/19bbb1eadf4f1c6bd761
* https://gist.github.com/jimeh/7d94f1000cfc9cba2893 (improved)
* https://gist.github.com/yuttie/2aeaecdba24256c73bf2 (fixed above)

## php builtin function browser

https://gist.github.com/yuya-takeyama/3963c64af6be037c277e

## peco + snippets

http://blog.glidenote.com/blog/2014/06/26/snippets-peco-percol/

## peco + vim

Put this in your `.vimrc`:

```vim
function! PecoOpen()
  for filename in split(system("find . -type f | peco"), "\n")
    execute "e" filename
  endfor
endfunction
nnoremap <Leader>op :call PecoOpen()<CR>
```

Now you can use the mapleader (backslash by default) and `op` to bring up a list of files in and underneath the current directory and use peco to select a file to open.

## peco + git branch (git checkout to branch)

https://gist.github.com/iori-o/ee6b19d08f0fc162a647

## bash + linux installer

https://gist.github.com/tobynet/eab44788828dd01c487c

## peco + git (add, reset, diff, revert code)
Put this in your `$HOME/.gitconfig`
```
[alias]
  ad = "!git ls-files --modified --others --exclude-standard | peco --initial-filter=Fuzzy | xargs -r git add --"
  df = "!git diff --name-only HEAD | peco --initial-filter=Fuzzy | xargs -r git diff HEAD --"
  rs = "!git diff --name-only --cached | peco --initial-filter=Fuzzy | xargs -r git reset -q --"
  rb = "!git diff --name-only HEAD | peco --initial-filter=Fuzzy | xargs -I {} -r sh -c 'git reset -q -- {}; git checkout -- {} 2>/dev/null'"
```

## peco + pass (copy or show)
Ensure `PASSWORD_STORE_ENABLE_EXTENSIONS` is set to `true`:

`export PASSWORD_STORE_ENABLE_EXTENSIONS=true`

Put the following in `$HOME/.password-store/.extensions/peco.bash` (or name it as you wish)
```bash
#!/usr/bin/env bash
this=$(find ~/.password-store -type f -name "*.gpg" \
           | sed 's@'"$HOME"'/\.password-store/\(.\+\?\)\.gpg@\1@' \
           | peco --prompt="[pass]")

[[ -n "$this" ]] && pass $1 $this
```
Then `chmod a+x "$HOME/.password-store/.extensions/peco.bash"`. 

Use `pass peco` to choose which password to show. To copy, you can use `pass peco -c` (alternatively, replace `$1` with `-c` to copy by default).

## peco + apt

Something like the function below can make installing packages you don't know the *exact name* much easier:

```
function iapt() {
    if [ -z "$1" ]; then
        echo "Usage: iapt <initial search string> - select packages on peco and they will be installed" 
    else 
        sudo apt-cache search $1 | peco | awk '{ print $1 }' | tr "\n" " " | xargs -- sudo apt-get -y install
    fi  
}
```
