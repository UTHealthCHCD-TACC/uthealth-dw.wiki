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
    mutate(new_variable = variable1 + variable2) %>%  #creates a new variable that is the sum of variables 1 and 2
    rename(new_variable_name = old_variable_name)
```
Using pipes, the '%>%' operator allows chaining of a sequence of operations, allowing us to avoid messy code, and makes it easy to add steps within a pipeline. This wiki won't exhaustively go into pipes notation as that is a very large topic, but it is included here for newer R coders who may not know it exists.


## Exporting as CSV

## Exporting as Excel spreadsheet