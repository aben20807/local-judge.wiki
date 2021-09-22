Tab and newline testing  
[[TL;DR --> delta]](https://github.com/aben20807/local-judge/wiki/DiffCommand#delta)

## git diff

```
DiffCommand = git diff --no-index --color-words {answer} {output}
```
![image](https://user-images.githubusercontent.com/14831545/134275607-bd1cc08b-5463-4632-8a44-5defbaa31b33.png)

```
DiffCommand = git diff --no-index --color --word-diff-regex=. {answer} {output}
```
![image](https://user-images.githubusercontent.com/14831545/134275723-3d2a7e69-738d-4768-a475-c39219f98a92.png)

## diff

```
DiffCommand = diff -yW"`tput cols`" --color {answer} {output}
```
![image](https://user-images.githubusercontent.com/14831545/134275801-57425255-d967-47dd-9658-b93a5940c828.png)

## [colordiff](https://www.colordiff.org/)
```
DiffCommand = colordiff -yW"`tput cols`" {answer} {output}
```
![image](https://user-images.githubusercontent.com/14831545/134275878-2ccc00a5-e14b-417d-b753-e71ff1b8bd9a.png)

## od + diff
```
DiffCommand = printf "%$((`tput cols`/-2))s%s\n" "Answer" "Your output" && diff -y -W`tput cols` <(od -c {answer})  <(od -c {output})
```
![image](https://user-images.githubusercontent.com/14831545/134276019-465348b8-49dd-4344-8afb-c93221f410d8.png)

## [delta](https://github.com/dandavison/delta)
+ install: https://github.com/aben20807/local-judge/issues/10#issuecomment-924004383
```
DiffCommand = delta -s --syntax-theme "Monokai Extended Bright" -w"`tput cols`" --file-style white --file-decoration-style omit --hunk-header-style omit --paging never {answer} {output}
```

![image](https://user-images.githubusercontent.com/14831545/134276205-347f924a-7fc2-496c-8f9f-e3e823992190.png)

