Karma offers to commands to transform the values in cells to create new columns. 
* `PyTransform` allows you to type expressions in Python to define data transformations
* `Transform` allows you to define the tranformations by providing examples.

You invoke both commands from the menu of commands available on all columns:
[[images/column-menu.png|center|frame|Column menu]]

##Transformations Using Python

The screenshot below illustrates the use of the `PyTransform` command.
Suppose you want to transform the `Measurements` column to extract the measurements of artwork frames. These are the parts of the string following the letter `f` (e.g., `f 14 1/2 x 32 1/4`).
You select `PyTransform` in the menu of the `Measurements` column, and Karma shows you the following dialogue where you specify how to perform the transformation: 
[[images/python-transform.png|center|frame|Python transformation dialogue]]

The main part of the dialogue is the area where you can enter the Python code.

##Transformations Using Examples