```
DiffCommand = git diff --no-index --color-words {answer} {output}
DiffCommand = git diff --no-index --color --word-diff-regex=. {answer} {output}
DiffCommand = printf "%$((`tput cols`/-2))s%s\n" "Answer" "Your output" && diff -y -W`tput cols` <(od -c {answer})  <(od -c {output})
```