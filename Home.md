# fzy

## Examples

Here are some scripts people have built using fzy. Please feel free to add your own.

### Search for a file and open it in vim

```
FILE=$(ag -l -g '' | fzy) && vim "$FILE"
```

## cd into a directory

This has to be a shell function (not script file) in order to use `cd`

```
fcd(){
  cd "$(find -type d | fzy)"
}
```

### Search for a gem and open a new tmux window in its directory
```
#!/bin/sh
GEM=$(bundle list | cut -f 4 -d' ' | fzy)
DESTINATION=$(bundle show $GEM)
tmux new-window -c "$DESTINATION" -n "$GEM"
```

### Select some text to add to the clipboard

```
alias fzyank='fzy | xclip'
```