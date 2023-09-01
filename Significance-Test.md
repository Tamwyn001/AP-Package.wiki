You can run a significance test to see how good two values matches eachother.

# How to
Execute the .py script. The programm asks you the `value` and the `uncertainty` of two variables. You then enter the `wished difference` between the values and the programm tells you how good the `match` is.

A match over 95 % is successfull. You then get a Latex ready text with a table of the test parameters.

# Theorie
We have to dive a bit in the theorie to understand the code.

We take in accound two values with there respective uncertainty: `A`, `u(A)`, `B`, `u(B)`.

Concidering the rules of the normal distribution, the probaility that a the difference `d` has at least `t` standart deviation `S` from the wished difference `d_wished` is given by the gauss error function. 

We have `d = abs(A -B)` ,`u(d) = sqrt(u(A)^2 + u(B)^2)` and `S = abs(d - d_wish)/u(d)`

![image](https://github.com/Tamwyn001/AP-Package/assets/50194395/510073ce-3b41-44a2-90d5-5eb291444bb2)

Which means the `match` between our values is:

![image](https://github.com/Tamwyn001/AP-Package/assets/50194395/276b91fe-2345-4600-90ad-325ed7296050)

# Implementation
## Python
We ask the user for all the values `A`, `u(A)`, `B`, `u(B)` and `d_wished`. We calculate `d`, `u(d)` and `t` as mentioned in the theorie tab. We then find was is `P(in)` for the calculated `t`.

There is the file `ProbaGaussIn.dat` wich gives these values for `t \in [0,5]` for bigger t we have `t = 1`. This file handles t with a precision of 0.0001.

We then just comput `1 - P(in)` as the `match`  and output a text with a latex ready table featuring: `A`, `B`, `d`, `d_wished`, `t` and `match`.

## Computation of ProbaGaussIn.dat
We have a cpp code called `GenerateGaussErrorFunction.cpp`. The taks is to generate an array of `Data` wdich are used to store a `t` asnd the associated probability `P(in)`. We calculate the value at a given `t` with the methode `gauss_at_point()`. For each `t` in range `z in [-5,5]` we integrate (Rieman) the values from -t to t. The output is then written in the `ProbaGaussIn.dat` file. 

As we increase the precision, we get more value and precision over `t` but also more precision over `P(in)`, then this is a Rieman integral.



