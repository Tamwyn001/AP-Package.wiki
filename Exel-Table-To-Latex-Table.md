This script allows you to input a `.csv ` file and get the `Latex` ready format of it!

* `open_csv(file_path : str)` ist used to open a csv file and transform it to a `list`
* `generate_latex(csv_data : list)` takes a list (from csv generated) and outputs the according Latex code.
* `print_latex(latex_command : str)` uses generated latex command, removes the "§" delimiters and print it. Basically we don't need this if we replace the "§" with the command "\n" in `generate_latex(...)`but I didn't know that at that time.. 

# How to
The syntaxe to print your own csv file is:

     print_latex(generate_latex(open_csv("C:\\my_path")))

> 🔥 It´s important to use `\\` for the path, otherwise it will for exemple "\n" in "...\nitrogene" will make a line break.