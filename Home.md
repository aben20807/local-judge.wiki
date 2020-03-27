Welcome to the local-judge wiki!

## TA config

### Moodle
+ judge.conf:
```
[Config]
BuildCommand = make
Executable = myscanner
Inputs = ./judge_resources/input/*.c
TempOutputDir = /tmp/output
DiffCommand = git diff --no-index --color-words
DeleteTempOutput = true
AnswerDir = ./judge_resources/answer
AnswerExtension = .out
ExitOrLog = exit
```
+ ta_judge.conf:
```conf
[TaConfig]
StudentsZipContainer = ./zip/*
StudentsPattern = (Compiler_(\w*)_HW1)\.(.*)
StudentsExtractDir = ./extract
ScoreOutput = hw1.xlsx
```
+ File architecture:
```txt
.
├── extract/
├── hw1.xlsx
├── judge.conf
├── judge.py
├── judge_resources/
│   ├── answer/
│   └── input/
├── ta_judge.conf
├── ta_judge.log
├── ta_judge.py
└── zip/
```