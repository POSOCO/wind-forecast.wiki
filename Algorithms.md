## Using Wind Forecast and installed capacity
1. Let a generating plant have an installed capacity of I MW.
2. Let the speed of wind at a particular instant of time be v Km/hr
3. Then the power generation g per unit installed capacity would be a function of v and I as follows
```
g = (a*v^3 + b*v^2 + c*v + d)
```
and so the total plant generation would be 
```
G = g*I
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