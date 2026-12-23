# robosys2026_linear_fit
This repository is for the Robot Systems Engineering 2026 course in CIT.

## LICENCE
- This software package is permitted for redistribution and use under the 3-clause BSD license.
- © 2026 Soya Yamamoto

## install
```
$ sudo apt install python3-numpy
$ git clone https://github.com/YamamotoSoya/robosys2026_linear_fit.git
$ cd robosys2026_linear_fit
```

## approx command
![test](https://github.com/YamamotoSoya/robosys2026_linear_fit/actions/workflows/approx_test.yml/badge.svg)
This command output an approximation function from a CSV file.

### example test
- test line.csv
```
$ cat testdata/line.csv | ./approx
2.0000 1.0000
```

## dependent
- Python
  - 3.10~3.14 tested
- NumPy

## test environment
- Ubuntu 24.04 LTS

