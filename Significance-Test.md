You can run a significance test to see how good two values matches eachother.

Execute the .py script. The programm asks you the `value` and the `uncertainty` of two variables. You then enter the `wished difference` between the values and the programm tells you how good the `match` is.

A match over 95 % is successfull.

### Theorie
We have to dive a bit in the theorie to understand the code.

We take in accound two values with there respective uncertainty: `A`, `u(A)`, `B`, `u(B)`.

Concidering the rules of the normal distribution, the probaility that a the difference `d` has at least `t` standart deviation from the wished difference `d_wished` is given by the gauss error function. 

We have `d = abs(A -B)` ,`u(d) = sqrt(u(A)^2 + u(B)^2)` and `t = abs(d - d_wish)/u(d)`

![image](https://github.com/Tamwyn001/AP-Package/assets/50194395/510073ce-3b41-44a2-90d5-5eb291444bb2)

Which means the `match` between our values is:

![image](https://github.com/Tamwyn001/AP-Package/assets/50194395/276b91fe-2345-4600-90ad-325ed7296050)



