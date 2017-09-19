After running the SMEFTrunner module, the results for the SMEFT parameters are saved in the array outSMEFTrunner as a function of _t = log_10(mu)_.

Getting the value of a given SMEFT parameter at a given scale _t0_ can be done using 

`position = FindParameterSMEFT[parameter]`

and then 

`outSMEFTrunner[[position]]/.t->t0`


Parameters global array