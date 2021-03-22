This page contains a summary of the possible issues found during the benchmark of Eko against Apfel.

* **Q^2**: 10e3, 10e4 
* **SV** means: XIR = 1/sqrt(2), sqrt(2)
* **IC** means: IC=1, mc, Qmc = 2.

## ZM

|     | LO    | NLO       | SV_NLO | IC_NLO | NNLO     |SV_NNLO   |
|-----|-------|-----------|--------|--------|----------|----------|
| EXA | T24   | S, T24    | ALL    | T24    | T24      | ALL      |
| EXP | S,T24 | S, g, T24 | ALL    | T24    | S,T15,T24| ALL      |
| TRN | S,T24 | ALL       | ALL    | S, T24 | **broken** | **broken** |


## FFNS

|     | LO | NLO          | SV_NLO      | IC_NLO   | NNLO   |SV_NNLO      |
|-----|----|--------------|-------------|----------|--------|-------------|
| EXA | ok | ok           | ok          | ok       |ok      |ok           |
| EXP | ok | ok           | g @ XIR=0.7 | g @low x |ok      |S,g @ XIR=0.7|
| TRN | ok | V,g @ low x  | V,g         | low x    |**broken** |**broken**|