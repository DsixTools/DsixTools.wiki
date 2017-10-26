[python-smeftrunner](https://github.com/DsixTools/python-smeftrunner) is a Python implementation of the **SMEFTrunner** module written by Xuanyou Pan and David Straub.  

DsixTools now provides an interface to python-smeftrunner, allowing the user to run the numerical evolution of the SMEFT RGE using python-smeftrunner within a Mathematica notebook.    

Running python-smeftrunner from DsixTools can be done after loading the **SMEFTrunner** module using 

`RunRGEsSMEFTpython["Options.dat", "wc_input_card.dat","sm_input_card.dat"];`

This command will load the input cards for the Wilson coefficients and the Standard Model parameters and extract the initial and final energy scales for the RGE evolution from the _Options.dat_ card.  

After running it should produce the message

`Running`

`Using the python-smeftrunner package by Xuanyou Pan and David Straub`

`Website: https://github.com/DsixTools/python-smeftrunner`

`Running finished!`

`Input: SMEFT Wilson coefficients`

and produce a file _Output_SMEFTrunner.dat_ with the output.  


    