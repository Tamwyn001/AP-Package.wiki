The Enhanced terminal scripts allow you to get colored text and headers in the terminal.

# How to
To [color or modify](https://github.com/Tamwyn001/AP-Package/wiki/Enhanced-terminal#-headers) a string, just concatenate an bcolor.PARAM in the string! We can also use the [header functions](https://github.com/Tamwyn001/AP-Package/wiki/Enhanced-terminal#-headers) to organise the terminal output.

# 🎉 Coloring
We have the classe `bcolors` with differents parameters :

Colors:
* `PURPLE`
* `OKBLUE`
* `OKCYAN`
* `OKGREEN`
* `WARNING`
* `FAIL`

Text:
* `BOLD`
* `UNDERLINE`

To reset the text back to the normal we use `ENDC`.

# 📑 Headers
You can use the functions `print_title(str)` to print a title 
and `print_category(str)` to print a specific category.

`print_title("Title Exemple")` gives:

     _.-**Title Exemple**-._

print_category("Category Exemple") gives:

     -----[Category Exemple]-----

 and is randomely colored.
 