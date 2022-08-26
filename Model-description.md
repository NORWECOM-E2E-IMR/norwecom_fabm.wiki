
# Phytoplankton

## Growth

$P = P_{max} * min(L_{lim}, N_{lim}, P_{lim}, Si_{lim}) * DIA$

The maximum growth rate was made temperature dependent using an exponential function:

$P_{max} = A_{1} * exp(A_{2} * T)$

The substrate limitation terms were calculated using

$S_{lim} = \frac{S}{S + \left(\frac{P_{max_{o}}}{\alpha_{S}}\right)}$



## Respiration

## Mortality

## Differential equations

$\frac{\delta N}{dt} = R_{DIA} + R_{FLA} + CC_{4} * DET - (P_{DIA} + P_{FLA}) $