## File architecture
```txt
.
├── extract/ (generated)
├── hw1.xlsx (generated)
├── student.xlsx
├── judge.py
├── judge_resources/
│   ├── answer/
│   └── input/
├── ta_judge.conf
├── ta_judge.log (generated)
├── ta_judge.py
└── zip/
```

## hw1
```conf
[Config]
BuildCommand = make clean && make
Executable = myscanner
RunCommand = ./myscanner < {input} > {output}
Inputs = ./judge_resources/input/*.go
TempOutputDir = /tmp/output
DiffCommand = git diff --no-index --color-words {answer} {output}
# DiffCommand = colordiff -y {answer} {output}
DeleteTempOutput = true
AnswerDir = ./judge_resources/answer
AnswerExtension = .out
ExitOrLog = log
ScoreDict = {"0":"0","1":"30","2":"50","3":"60","4":"70","5":"75","6":"80","7":"85","8":"90","9":"95","10":"100","11":"105"}
Timeout = 3

[TaConfig]
StudentList = student.xlsx
StudentsZipContainer = ./zip/*
StudentsPattern = (Compiler_(\w*)_HW1)\.(.*)
# StudentID_HW1.zip
UpdateStudentPattern = Compiler_{student_id}_HW1
StudentsExtractDir = ./extract
ScoreOutput = hw1.xlsx
ExtractAfresh = true
```

## hw2
```conf
[Config]
BuildCommand = make clean && make
Executable = myparser
RunCommand = ./myparser < {input} > {output}
Inputs = ./judge_resources/input/*.go
TempOutputDir = /tmp/output
DiffCommand = git diff --no-index --color-words {answer} {output}
# DiffCommand = colordiff -y {answer} {output}
DeleteTempOutput = true
AnswerDir = ./judge_resources/answer
AnswerExtension = .out
ExitOrLog = log
ScoreDict = {"0":"0","1":"30","2":"50","3":"60","4":"70","5":"75","6":"80","7":"85","8":"90","9":"95","10":"100","11":"105"}
Timeout = 3

[TaConfig]
StudentList = student.xlsx
StudentsZipContainer = ./zip/*
StudentsPattern = (Compiler_(\w*)_HW2)\.(.*)
# StudentID_HW2.zip
UpdateStudentPattern = Compiler_{student_id}_HW2
StudentsExtractDir = ./extract
ScoreOutput = hw2.xlsx
ExtractAfresh = true
```

## hw3
```conf
[Config]
BuildCommand = make clean && make
Executable = mycompiler
RunCommand = ./mycompiler < {input} && make -s Main.class && make -s run > {output} || echo "hw3.j does not exist" > {output}
Inputs = ./judge_resources/input/*.go
TempOutputDir = /tmp/output
DiffCommand = git diff --no-index --color-words {answer} {output}
# DiffCommand = colordiff -y {answer} {output}
DeleteTempOutput = true
AnswerDir = ./judge_resources/answer
AnswerExtension = .out
ExitOrLog = log
ScoreDict = {"0":"0","1":"30","2":"50","3":"60","4":"70","5":"75","6":"80","7":"85","8":"90","9":"95","10":"100","11":"105"}
Timeout = 3

[TaConfig]
StudentList = student.xlsx
StudentsZipContainer = ./zip/*
StudentsPattern = (Compiler_(\w*)_HW3)\.(.*)
# StudentID_HW2.zip
UpdateStudentPattern = Compiler_{student_id}_HW3
StudentsExtractDir = ./extract
ScoreOutput = hw3.xlsx
ExtractAfresh = true
```