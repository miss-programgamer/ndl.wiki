# Variables

    name Type = value

Variables are declared by specifying their name and type, then optionally assigning them an initial value. As with everything in ndl, no semicolon is required to end this statement. Variables can hold values such as text and numbers and may be reused as part of mathematical expression or later altered in some way.

## Example

    count Integer = 10
    print_line count

    count = count + 10
    print_line count

The first line creates a variable named `count` restricted to integer numbers, then sets it to the numerical value 10. Then, the number is printed to the console, incremented by 10, and printed again, which results in the following output:

    10
    20