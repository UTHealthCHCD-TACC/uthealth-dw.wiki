# Overview

# R
## Data manipulation
For minor data manipulation, the base `R` package works just fine. However, pipes notation from the `magrittr` package (included in `dplyr`) is useful for more advanced data manipulation and is more human-readable. Example:

```R
#sample pipes notation
new_df = starting_df %>%
    left_join(df2, by = c("key1" = "key2") %>%
    select(variable1, variable2, variable3) %>%
    filter(variable1 < 10) %>%                        #similar to a where statement in SQL
    mutate(new_variable = variable1 + variable2) %>%  #creates a new variable
    rename(new_variable_name = old_variable_name)
```
Using pipes, the `%>%` operator allows chaining of a sequence of operations, allowing us to avoid messy code, and makes it easy to add steps within a pipeline. This wiki won't exhaustively go into pipes notation as that is a very large topic, but it is mentioned here for newer R coders who may not know it exists.

Resources:
Intro to pipes: https://www.datacamp.com/tutorial/pipe-r-tutorial
dplyr cheatsheet: https://www.rstudio.com/wp-content/uploads/2015/02/data-wrangling-cheatsheet.pdf
>(Note: the dplyr cheatsheet shows functions as they are used outside of pipes - using pipes notation, you don't have to keep specifying the dataframe you are operating on

## Exporting as CSV

## Exporting as Excel spreadsheet