## Step 1
+ Download the submitted files from moodle
+ e.g., `drive-download-20200916T141657Z-001.zip`
+ Unzip it and rename the output directory to `zip` and put it into a wrap folder, e.g., `compiler_hw3`
+ Download student's name and ID from moodle's score system to `student.xlsx`

## Step 2
+ Prepare the inputs and answers and put them into a folder named `judge_resources`

## Step 3
+ Open the wrap folder, i.e., `compiler_hw3`, and initialize the environment
```bash
$ virtualenv --python python3.6 env
$ source env/bin/activate
$ pip install openpyxl rarfile
```
+ Remember to install dependency packages, e.g, flex, bison, default-jdk

## Step 4
+ Clone this repo into wrap folder, i.e., `compiler_hw3`
```bash
$ git clone https://github.com/aben20807/local-judge.git
```
+ Copy the config file to wrap folder
```bash
$ cp local-judge/configs/hw3_ta_judge.conf ./ta_judge.conf
```

## After Step 1~4
```
compiler_hw3/
├── drive-download-20200916T141657Z-001.zip
├── env/
├── judge_resources/
│   ├── answer/
│   └── input/
├── local-judge/
├── student.xlsx
├── ta_judge.conf
└── zip/
```

## Step 5
+ Start to judge
```bash
$ python3 local-judge/judge/ta_judge.py
```

## Step 6
+ Result in `hw3.xlsx`
+ Judge log in `ta_judge.log`