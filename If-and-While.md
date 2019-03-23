# If and While

    if condition
        statements...
    
    while condition
        statements...

If statements are composed of the `if` keyword, a conditional expression, and an indented block of statements which are only executed if the expression is the boolean value `true`. The same principle applies to the While loop, although, as the name implies, it keeps going back to its condition as long as it is evaluated to be true.

## Example

    name String = "miguel"
    if name equals "miguel"
        print_line "miguel is miguel!"

The above statement creates a variable containing the text "miguel", then immediately checks that it is still equal to "miguel". If it is, it then prints to the console "miguel is miguel!" to indicate that the condition was met.

    count Integer = 8
    while not (count equals 0)
        print_line count
        count = count - 1

This simple loop prints the numbers 8 to 1 in decreasing order by repeatedly checking that count is not 0, printing count, then decreasing count by 1.