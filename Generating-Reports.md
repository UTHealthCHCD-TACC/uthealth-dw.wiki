# Storing and Sharing Reports

## Storing Reports - All Projects
- When a report is ready to be shared (i.e., first or new version is complete), place it in the appropriate project-specific folder.
- **If this version is replacing a previous version in a `Completed` folder (_which is only supposed to contain the most recent version of a completed file_) please move any other version(s) of the file to the `Archive` folder.**
- If your project doesn't have a designated place for reports and you are emailing reports, please initiate a discussion with the Team to determine an appropriate location to store reports.

## Sharing Reports - All Projects
- _**Please do not send reports via email to people with access to the report's location.**_ Rather, **send the folder location** of the report to whoever needs to view the report, e.g., when a report is ready for loading data into a dashboard and/or for review.
  - **TIP:** Sharing a screenshot of the file and folder is a quick way to indicate the path if you are viewing the path through a terminal.
- Please CC other colleagues who might need access to the file, such as a project manager.
- If the dashboard builder needs to access or copy the file, they can do that from the folder location that's been shared with them.

_**Failure** to update project folders with the most current versions of completed data reports and/or relying on email to transfer new versions of complete reports to be used to update/generate dashboards **can increase the risk of versioning problems** due to confusion about where the most current version of the data resides._

## Storing and Sharing Reports - 5 Agencies
When a report is ready for Madhuri to load in Tableau:
- Place it in the `Completed` folder and move previous file versions in `Completed` to the `Archive` folder.
- Send an email to Madhuri (CC Rachel Neave) that the report is ready to be imported to Tableau. **Include a screenshot of the path**, for example:
![image](https://github.com/UTHealthCHCD-TACC/uthealth-dw/assets/64114008/8869344e-6c38-4f14-8b3e-9f8511c3d567)


# Code for Generating Reports

# R
## Data manipulation
For minor data manipulation, the base `R` package works just fine. However, pipes notation from the `magrittr` package is useful for more advanced data manipulation and is more human-readable. Example:

```R
#install tidyverse package
if (!require("pacman")) install.packages("pacman")
pacman::p_load(tidyverse)
# Note that magrittr is the required package for '%>%' but other
# functions (joins, selects, filters) require dplyr.
# dplyr is part of tidyverse, which is a collection of useful data manipulation
# packages, so it's easiest to just install the whole thing

#sample pipes notation
new_df <- starting_df %>%
    left_join(df2, by = c("key1" = "key2") %>%
    select(variable1, variable2, variable3) %>%
    filter(variable1 < 10) %>%                        #similar to a where statement in SQL
    mutate(new_variable = variable1 + variable2) %>%  #creates a new variable
    rename(new_variable_name = old_variable_name)
```
Using pipes, the `%>%` operator allows chaining of a sequence of operations, allowing us to avoid messy code, and making it easier to add steps within a pipeline. This wiki won't exhaustively go into pipes notation as that is a very large topic, but it is mentioned here for newer R coders who may not know it exists.

**Hint**: Instead of typing `%>%` you can also press `ctrl`+`shift`+`M`

### Resources
* Intro to pipes: https://www.datacamp.com/tutorial/pipe-r-tutorial
* dplyr cheatsheet: https://www.rstudio.com/wp-content/uploads/2015/02/data-wrangling-cheatsheet.pdf
* Note: the dplyr cheatsheet shows functions as they are used outside of pipes - using pipes notation, you don't have to specify the dataframe you are operating on
* Sure your code is pretty now, but it *could be prettier*. Here's a style guide for pipes! https://style.tidyverse.org/pipes.html

## Exporting as CSV
Exporting tables as CSV is useful when you need files that are machine-readable. No packages are required for exporting as CSV.

```R
#Sample code to export as CSV
write.csv(data_frame,"Q:\data.csv", row.names = FALSE)
```

## Exporting as Excel spreadsheet
Reporting as Excel spreadsheets is useful for human-readable documents with multiple sheets, formatting, colors, etc.

* NOTE that downstream applications are not advised once you export as Excel!
* Excel likes to auto-format data, including converting data that resembles dates into dates (even if they are not) and trimming leading zeroes.
* Always check your output to make sure it exported properly

### Required packages

There are multiple options for exporting to Excel in R, but the `xlsx` package has a java dependency that causes problems on CHCD servers. Packages that do not rely on java are `openxlsx` and `readxl`. I've been using `openxlsx` so the following code will all be based on `openxlsx`.

### Basic code
Steps for exporting to .xlsx:
1. Create a worksheet using `createWorkbook()`
2. Add a worksheet using `addWorksheet()`
3. Write to worksheet using `writeData()`
4. [Optional] Add in formatting
5. Save the Workbook using `saveWorkbook()`

```R
#install and load openxlsx
if (!require("pacman")) install.packages("pacman")
pacman::p_load(openxlsx)

#Create workbook
wb <- createWorkbook()

#Add worksheet
addWorksheet(wb, sheetName = "My Sheet") #this is sheet 1
addWorksheet(wb, sheetName = "Another Sheet") #this is sheet 2

#write data for sheet 1
writeData(wb, sheet = 1, "Some text to add", startCol=1, startRow=1)
writeData(wb, sheet = 1, my_df, startCol=1, startRow=3)

#write data for sheet 2
writeData(wb, sheet = 2, "More text", startCol=1, startRow=1)
writeData(wb, sheet = 2, another_df, startCol=1, startRow=3)

#save workbook
saveWorkbook(wb, file='Q:\my_workbook.xlsx', overwrite=TRUE)
```
### Formatting
To increase human-readability, we can add in formatting and other things. To add formatting using `openxlsx`, you have to first define a style, and then define the cells to apply that style to. Colors used in styles can be defined using either named colors ([R colors cheatsheet](http://www.stat.columbia.edu/~tzheng/files/Rcolor.pdf)) or hexadecimal (Example: #EDB2EE, one generator is [here](https://htmlcolorcodes.com/))

```R
#define styles
my_style <- createStyle(
  fgFill = "lavenderblush",
  border="TopBottomLeftRight",
  borderColour = "#000000",
  borderStyle="thin")

bold <- createStyle(textDecoration = c("BOLD"))

#Add style to a single cell
addStyle(wb, sheet = 1, style = my_style, cols = 1, rows = 2)

#Add style to multiple cells (use gridExpand=TRUE)
addStyle(wb, sheet = 1, style = my_style, cols = 1:3, rows = 1:15, gridExpand=TRUE)

#"STACK" a style on top of an existing styled cell
#This example makes the text in this styled cell bold
addStyle(wb, sheet = 1, style = my_style, cols = 1, rows = 2, stack=TRUE)

```
Full list of arguments for createStyle [here](https://rdrr.io/cran/openxlsx/man/createStyle.html).

Other useful formatting functions:

```R
#merge cells
mergeCells(wb, sheet = 1, cols = 1:3, rows = 1)

#set column widths
setColWidths(wb, sheet = 1, widths="auto", cols=1:15)

#freeze panes
freezePane(wb, sheet = 1, firstActiveRow = 3)
```


## Note on relative paths
When generating reports, hard-coding in the output locations of files can result in broken code if folder structure is changed. To avoid this, the `R` package `here` is useful for creating relative paths.

```R
#installing and loading required package
if (!require("pacman")) install.packages("pacman")
pacman::p_load(here)

# defining the relative locations
dir <- here("outputs")
path <- here("outputs", "my_report.xlsx")

# creates output folder if it does not exist
dir.create(file.path(dir), showWarnings = FALSE)

#save workbook to outputs folder
saveWorkbook(wb, file=path, overwrite=TRUE)
```
here() works a little differently if Github's involved - it likes to use the root folder of the Github branch as the top-level directory. The workaround for this is by using the `i_am()` function:

```R
# Example: your R markdown file is located in:
# H:/Github/TopLevelFolder/yourproject/subfolder/subfolder2/mycode.Rmd

#If we use the base here() function without any modifications...
dir <- here()
#dir directs to H:/Github/TopLevelFolder, which might not be where you want things to go

#If you pass in just the file name of the R markdown file
here::i_am("mycode.Rmd")
dir <- here()
# dir now will point to the folder where the code lives
# dir = H:/Github/TopLevelFolder/yourproject/subfolder/subfolder2

#You can control the layer to set as the root folder by passing relative paths to the i_am() function
here::i_am("subfolder2/mycode.Rmd")
dir <- here()
#dir now will point to H:/Github/TopLevelFolder/yourproject/subfolder
```
Additional information on how the `here` package works is [here](https://here.r-lib.org/).
