# Introduction

The program is designed to read a Html table from a file called input.txt (it must be in the same directory of the program) and get all the data into it. All data recovered from the table will be writte in a file (CleanData.txt) that allows you to simply take your clean data or to check it! Then the program allows you to redefine a layout for the table and create a new, clean Html table. This will be writte into output.txt

---

# The begining of the analysis

The program before analyzing the input.txt file will ask you for a reading begining point. Probably the best poit to begin the anaysis is the `<table>` tab, by the way if there is a `<tbody>` tag or something similar into the table it's better to use that a begining point for reading (**Note:** this will prevent the program from reading old table layout). The program will allow you to use custom tags but they **must not** have any kind of attribute, the must be generic! This rule will not apply to `<table>` and `<tbody>` tags, so `<table class="test">` as beging point for reading is fine an will note cause problems. 

**Note:** the program will accept only tags witout `<` and `>`

---

# Different kind of readings/analysis

The program allows you to use two different kind of readings: the **classic** reading that preserves the whole content of every cell (keeps links,images ...), the **clean** reading will remove any kind of Html tag from the cells (**Note:** links,images... will be removed!).
The program will always ask for the reading mode: answer "yes" means that you want to use the **clean** reading, answer "no" means that you want to use **classic** reading!

During reading, errors can occur, it's always a good practice to check (CleanData.txt) and quicly read program logs that will be printed in the console. (Example log: `123- **DATA** Elements: 4`. The first number is the table line number). If something went wrong the program will print near the log some error infos.

**Note:**The **classic** reading can easly make some errors during reading, so keep your eyes open! 


---

# Define a new layout for the output table

The most delicate part of the use is the the definition of a new user-defined layout that will contain old data!
Before asking the user to define a layout, the program will print the old table layout.

 All the colums names will be written into a line like: `Current Layout: -Name- -Course- -Date- -Relators- -Thesis- `.
 
The hyphen before and after the names are not part of them, but they make you uderstand where a name begin and end.

The new layout definition is composed only by one line that will be analyzed and used to create the new table.

**Note: the layout definition is case sensitive**  


### Defining a new column:
   
Every definition is composed by: a column name followed by the column content ended by the car: `|` (horizontal bar). This is a special character that **MUST NOT** appear anywhere in layout definition except at the end of column definition end! This char tells the program that a column layout definition is end, so be careful!

An exeple definition can be: `People=Name|`.

In this exaple: 
 * `People` is the new name of the column that we want to create
 * `=` state that the column name is ended and after this we will specify the content of that column   
 * `Name` state that we want to put the content of the old column named: Nome into the new one named: "Persone"    
 * `|` state the end of the column definition

The result of this definition will be a table with only one column named: "Persone" and its content will be the same as the old "Nome" column
   

### Kind of contents:  
 
The program support three kind of contents:
 * Names of columns of the old table: this will link the old column to the new one
 * Text: you can insert custom text (including Html tags) into column content. NoteL the text will appear in every cell of the column!
 * `*none` its an attribute that must be used alone, it will make an empty column where used!

All the contents (`*none` excluded) can be use unlimited times per column. If you want to make a complex content into a column, you canse use `+` to concatenate more contents. 
For example if we want to create a new table with three columns. In the first one we want to find a similar thing: `<Name> has gone to course: <Course>`, in the second one we want the date and then we want a empty column. The layout that you have to use is similar to this (in example we use old column names taken from the previuos examples): `People=Name+" has gone to course: "+Course|Date=Date|Empty=*none|`.  

In this example: 
 * `People` is the new name of the column that we want to create
 * `=` state that the column name is ended and after this we will specify the content of that column   
 * `Name` state that we want to put the content of the old column Name 
 * `"` state the beging and the end of a custom text
 * `Course` state that we want to put the content of the old column Course 
 * `|` state the end of the column definition
 * `Date` is the new name of the column that we want to create
 * `=` state that the column name is ended and after this we will specify the content of that column   
 * `Date` state that we want to put the content of the old column Date 
 * `|` state the end of the column definition
 * `Empty` is the new name of the column that we want to create
 * `=` state that the column name is ended and after this we will specify the content of that column   
 * `*none` state that we want to set the empty content for this column
 * `|` state the end of the column definition

   
### General informations about layout definition:
 * **layout definition is case sensitive!** 
 * all elements defined as content of column will be used in the same order that they are written
 * **must not** contain spaces, from this rule are excluded spaces into custom texts and into old column names
 * **must not** contain `|` and `+` except for telling the program to concatenete contents or to end column definition!
 * there is not a limit to the number of elments that made a column content definiton
 * there is no limit to the number of column that you want to add to the new table
 * **names and texts** must not contain `|` and `+` as said above
    
---
   
# Final phases
   
After defining new layout and pressing enter, the program will build a Html table (with user defined layout) with all the tags just set! If you want to see the table you only have to open the Output.html file.
    
**It's a good practice to make some manual controls to your data simply looking into CleanData.txt**