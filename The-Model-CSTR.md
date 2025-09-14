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

This gives us the molar flow rate (mol/hr) of Aspirin produced by the reactor which is controlled by two sliders, one for temperature (K), the other for Inlet volumetric flow of SA (L/hr), under constant pressure, these allow us to see how the reaction is affected by temperature and by changing concentrations. 
The reaction being modelled in this project under these conditions made it difficult to find literature values for Ahrrenius Constant (A) and Activation Energy (Ea), therefore a generic `Ea = 40,000 J/mol` [3] was assumed according to a range of activation energies for esterification reactions under H2SO4 acid catalyst. The value of A was then worked out by observing that the maximum amount of Aspirin in moles that could be produced is equal to the amount of moles of the limiting reagent (SA) or less, therefore `x <= 5212.858 mol/hr` at maximum inflow of SA.

>  `F_AS = r_AS * V_CSTR   |   max(F_AS) = 5212.858`

>  `F_AS = A * exp(-Ea/RT) * C_AA * C_SA * V_CSTR`

>  `A = F_AS / (exp(-Ea/RT) * C_AA * C_SA * V_CSTR`

>  `C_AA = 6611.813 / 5000 = 1.3224 (mol/L) |  C_SA = 5212.858 / 5000 = 1.0426 (mol/L)`

>  `A = 5212.858 / (exp(-40000/8.31 * 411) * 1.3224 * 1.0426 * 5000)`

>  `A = 92245.3032 L/(mol * hr)`

As the model must be able to predict output at a range of temperature, to make the process reflect more realistic scenarios, the decomposition curves for the reaction mixture must be taken into account. It is logical to observe that once the temperature has approached the lowest decomposition temperature of a reagent then the reaction would proceed as if that is the limiting reagent.

> <img width="1133" height="194" alt="image" src="https://github.com/user-attachments/assets/32e716cd-7603-46fd-b009-3d7d4859de92" />

Acetic anhydride has the lowest decomposition temperature therefore the decomposition curve was centered around 412K and the equation used was:

>  `F_AA = F_AA0 / (1 + exp(T - 412))`

> <img width="747" height="461" alt="image" src="https://github.com/user-attachments/assets/1ead8e0f-8f20-427c-9538-fdeaadd2b500" />



***


# Citations

[1] - 7. Solen, K.A.; Harb, J. Introduction to Chemical Engineering: Tools for Today and Tomorrow, 5th Edition; 5th ed.; Wiley Global Education, 2010; pp. 141–153; ISBN 9781118139745.

[2] - 6. Cunningham, B. Simulating an Ideal Stirred Tank Reactor System Available online: https://www.comsol.com/blogs/simulating-an-ideal-stirred-tank-reactor-system (accessed on 7 September 2025).

[3] - 8. Nandiwale, K.Y.; Niphadkar, P.S.; Deshpande, S.S.; Bokade, V.V. Esterification of Renewable Levulinic Acid to Ethyl Levulinate Biodiesel Catalyzed by Highly Active and Reusable Desilicated H-ZSM-5. Journal of Chemical Technology & Biotechnology 2013, 89, 1507–1515, doi:https://doi.org/10.1002/jctb.4228 (accessed on 7 September 2025).