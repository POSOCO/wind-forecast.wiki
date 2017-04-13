## Using Wind Forecast and installed capacity
1. Let a generating plant have an installed capacity of ```I1``` MW.
2. Let the speed of wind at a particular instant of time be ```v1``` Km/hr
3. Then the power generation ```g1``` per unit installed capacity would be a function of v1 and I1 as follows
```
g1 = (a1*v1^3 + b1*v1^2 + c1*v1 + d1) = f1(v1)
```
and so the total plant generation would be 
```
G1 = g1*I1 = f1(v1)*I1
```
4. Now using historical data of wind speeds, plant generation for say 1 month, we can use polynomial regression to derive the values of ```a1, b2, c2, d2```
5. Hence we have fit a polynomial regression model to convert a plant wind speed to MW
6. Using weather forecast APIs we can get the wind speed at the generating plant for tomorrow
7. We will feed this wind speed to the regression model and derive the MW generation for tomorrow
8. For a complete state, we can add all the generator equations to get the state wind energy
9. Therefore State wind energy is
```
G = G1 + G2 + ... + Gn = f1(v1)*I1 + f2(v2)*I2 + f3(v3)*I3 + ... + fn(vn)*In
```

## Using Historical Data
#### Factors considered for MU (for Nth day) forecast are
1. N-1 & N-2 Days Generation
2. Average wind generation of N-2 to N+2 days for past four years
3. N-5 TO N for past data & N-5 to N-1 FOR PRESENT DATA

#### Factors calculation for a particular block with respect to the average wind generation:
1. Year wise factors calculation for (Average of N+2 to N-2 Days) for four years.
2. Average of factors for last 2 days.
3. Block wise Factors calculation for next day as weighted average of past year factor & last 2 days factors.
4. Multiplication of AVERAGE MW of the day with these factors gives block wise forecast for the day. 

#### Half an Hour before revision depending on actual generation during the day:
1. Deviation of day ahead forecast from actual generation shall be monitored on continuous basis.
If the error is more than 150MW on either side, forecast shall be revised from the third time
block given based on magnitude of Error. 