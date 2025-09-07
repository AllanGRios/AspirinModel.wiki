# Continuous Stir Tank Reactor [1]

A Continuous Stir Tank Reactor (CSTR) is a cylindrical tank reactor with inflow and outflow pipes aswell as a stirrer which constantly mixes the reaction mixture such that the concentrations are constant everywhere in the entire volume or as close to constant as possible. As with any reactor system, a mass balance must be done to begin to calculate all the desired values. For a mass balance it is important to always keep in mind **Mass In = Mass Out** (as long as it is not a nuclear reaction where mass can be converted to energy).

> <img width="325" height="382" alt="image" src="https://github.com/user-attachments/assets/39d44566-2925-4dfe-aac0-4791f9289c73" />

> _Figure 1 - Annotated CSTR components according to [2]_

# Project Model CSTR

In this project, a 5000L CSTR was chosen to reflect an average industrial scale reactor, this will be used for `V_CSTR` variable which is useful for calculating `C_AA, C_SA` and `RT` (Reactor Concentrations and Residence Time). The limiting reagent for this industrial process is the Salicylic Acid (SA) with a 1.25 eq of Acetic Anhydride (AA). The feeds are adjusted such that the total fluid in the CSTR is always 5000L, making sure that the maximum inflow of SA is limited to a value which fully saturates the DMSO solvent. This is achieved by having **[ Φv_SA = Φv_SA, Φv_AA = 1.25 Φv_SA, Φv_DMSO = -2.25 Φv_SA + 5000 ], this is an important relation which allows a variety of concentrations never exceeding the maximum solvent saturation ( Assumption of 10% solubility by volume of SA in DMSO for simplicity )[COME BACK LATER : ADJUST VALUES IN CODE TO FIT NEW FINDINGS]**. 

The reaction SA + AA → AS (Aspirin) has a rate which can only be determined experimentally, therefore for the model we assume it is second order.
>  `r = k[Ca][Cb]`

>  `r_SA = k[C_SA][C_AA]`

>  `k = A * exp(-Ea / RT)`

>  `r_SA = A * exp(-Ea / RT) * [C_SA][C_AA]`

A material balance on AS shows us:
>  `dN/dt = F0 - FAS + r_AS * V_CSTR` (`dN/dt = 0` the reaction is done in an ideal CSTR)

>  `0 = F0 - FAS + r_AS * V_CSTR` (`F0 = 0` no aspirin is at the inlet stream)

>  `0 = -FAS + r_AS * V_CSTR`

>  `FAS = r_AS * V_CSTR`

This gives us the molar flow rate (mol/hr) of Aspirin produced by the reactor which is controlled by two sliders, one for temperature (K), the other for Inlet volumetric flow of SA (L/hr), under constant pressure, these allow us to see how the reaction is affected by temperature and by changing concentrations. To work out Aspirin was produced an expression had to be made where



***


# Citations

[1] - 7. Solen, K.A.; Harb, J. Introduction to Chemical Engineering: Tools for Today and Tomorrow, 5th Edition; 5th ed.; Wiley Global Education, 2010; pp. 141–153; ISBN 9781118139745.

[2] - 6. Cunningham, B. Simulating an Ideal Stirred Tank Reactor System Available online: https://www.comsol.com/blogs/simulating-an-ideal-stirred-tank-reactor-system (accessed on 7 September 2025).