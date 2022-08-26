
# Phytoplankton

## Growth

$G_{DIA} = G_{max} * min(L_{lim}, N_{lim}, P_{lim}, Si_{lim}) * DIA$

The maximum growth rate was made temperature dependent using an exponential function:

$G_{max} = A_{1} * exp(A_{2} * T)$

The substrate limitation terms were calculated using

$S_{lim} = \frac{S}{S + \left(\frac{G_{T_{ref}}}{\alpha_{S}}\right)}$

Where $G_{T_{ref}}$ is the maximum growth rate at the reference temperature $T_{ref}$, and $\alpha_{S}$ is the affinity for substrate $S$.



## Respiration

## Mortality

## Differential equations

$\frac{\delta N}{dt} = R_{DIA} + R_{FLA} + CC_{4} * DET - (P_{DIA} + P_{FLA}) $