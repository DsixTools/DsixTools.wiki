After running the **SMEFTrunner** module, the results for the SMEFT parameters are saved in the array **outSMEFTrunner** as a function of _t = log_10(mu)_.

Getting the value of a given SMEFT parameter at a given scale _t0_ can be done using 

`position = FindParameterSMEFT[parameter]`

and then 

`outSMEFTrunner[[position]]/.t->t0`


The first command `FindParameterSMEFT[parameter]` is used to find the location of a given SMEFT parameter on the Parameters global array. The ordering of the Parameters global array is described in Table 7 of the [manual](https://dsixtools.github.io/files/manual.pdf).     

For example, finding the location of the Higgs mass term is done via 

`FindParameterSMEFT[m2]`

which would return `{5}`.  The input to `FindParameterSMEFT[]` should be in the form provided on the column "Elements" in Table 7 of the [manual](https://dsixtools.github.io/files/manual.pdf).


