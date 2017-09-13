The SMEFT up to dimension six contains a very large number of parameters once the flavour structure is taken into account.  Operators involving fermions usually posess specific symmetries under the exchange of flavour indices which must be taken into account.   

In DsixTools, the user only has to give as input an irreducible set of parameters while the rest is derived internally taking into account the corresponding flavour symmetries of the operators.  In the same way, the DsixTools output only presents the values for this irreducible set of parameters.   The organization of the SMEFT parameters used in DsixTools is specified on the [manual](https://dsixtools.github.io/files/manual.pdf) in Appendix E.1 _"SMEFT parameters"_.
  
Each SMEFT operator is assigned a **Category** according to its symmetries under the exchange of flavour indices.  A **Type** label is also given to provide further information.   

For example, all objects with no flavour indices are assigned to the **Category** **0** and are of **Type** **0F** (cero flavour indices).  


The rest of the coefficients belong to the following **Categories**:


***

**1:** 2F general 3 × 3 matrix

**2:** 2F Hermitian matrix

**3:** 4F general 3×3×3×3 object

**4:** 4F two identical fermion currents

**5:** 4F two independent fermion currents

**6:** 4F two identical fermion currents - special case C_ee

**7:** 4F Baryon-number-violating - special case C_qque

**8:** 4F Baryon-number-violating - special case C_qqql

**9:** 2F symmetric matrix


***

The list of independent coefficients in each category is given in Table 8 of the [manual](https://dsixtools.github.io/files/manual.pdf). 


`WC4F[[1,1,2,1]]=WC4F[[1,1,1,2]];
WC4F[[1,1,3,1]]=WC4F[[1,1,1,3]];
WC4F[[1,1,3,2]]=WC4F[[1,1,2,3]];
WC4F[[2,1,1,1]]=WC4F[[1,2,1,1]];
WC4F[[2,1,1,2]]=WC4F[[1,2,2,1]];
WC4F[[2,1,1,3]]=WC4F[[1,2,3,1]];
WC4F[[2,1,2,1]]=WC4F[[1,2,1,2]];
WC4F[[2,1,2,2]]=WC4F[[1,2,2,2]];
WC4F[[2,1,2,3]]=WC4F[[1,2,3,2]];
WC4F[[2,1,3,1]]=WC4F[[1,2,1,3]];
WC4F[[2,1,3,2]]=WC4F[[1,2,2,3]];
WC4F[[2,1,3,3]]=WC4F[[1,2,3,3]];
WC4F[[2,2,2,1]]=WC4F[[2,2,1,2]];
WC4F[[2,2,3,1]]=WC4F[[2,2,1,3]];
WC4F[[2,2,3,2]]=WC4F[[2,2,2,3]];
WC4F[[3,1,1,1]]=WC4F[[1,3,1,1]];
WC4F[[3,1,1,2]]=WC4F[[1,3,2,1]];
WC4F[[3,1,1,3]]=WC4F[[1,3,3,1]];
WC4F[[3,1,2,1]]=WC4F[[1,3,1,2]];
WC4F[[3,1,2,2]]=WC4F[[1,3,2,2]];
WC4F[[3,1,2,3]]=WC4F[[1,3,3,2]];
WC4F[[3,1,3,1]]=WC4F[[1,3,1,3]];
WC4F[[3,1,3,2]]=WC4F[[1,3,2,3]];
WC4F[[3,1,3,3]]=WC4F[[1,3,3,3]];
WC4F[[3,2,1,1]]=WC4F[[2,3,1,1]];
WC4F[[3,2,1,2]]=WC4F[[2,3,2,1]];
WC4F[[3,2,1,3]]=WC4F[[2,3,3,1]];
WC4F[[3,2,2,1]]=WC4F[[2,3,1,2]];
WC4F[[3,2,2,2]]=WC4F[[2,3,2,2]];
WC4F[[3,2,2,3]]=WC4F[[2,3,3,2]];
WC4F[[3,2,3,1]]=WC4F[[2,3,1,3]];
WC4F[[3,2,3,2]]=WC4F[[2,3,2,3]];
WC4F[[3,2,3,3]]=WC4F[[2,3,3,3]];
WC4F[[3,3,2,1]]=WC4F[[3,3,1,2]];
WC4F[[3,3,3,1]]=WC4F[[3,3,1,3]];
WC4F[[3,3,3,2]]=WC4F[[3,3,2,3]];`