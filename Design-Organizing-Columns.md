This page presents the design to support reorganizing columns in Karma. 
The goal is to enable users to reorder and to hide/un-hide columns.
The tricky part is dealing with the hierarchy because the columns of a nested table can be reordered, but only within its containing table.

Adobe Illustrator (AI) has a good interface to reorder and to hide/un-hide layers, which maps exactly to our problem. 
The following figure shows the AI interface for working with layers.

Each layer represents a column.
When a column contains a nested table, then it contains nested entries (e.g., `Layer 3`).
In Karma, we don't need the white rectangle, so our design should not have it.

[[images/design/organizing-columns/organizing-columns-layout.png|center|frame|Screenshot of AI layer reordering toolbar]]

### Behavior for hiding/un-hiding columns
* Expand/Collapse icon: the user can click the icon to expand or collapse the contents of nested tables.
* Show/Hide icon: the user can toggle the visibility of a column by clickin on the eye icon.
The eye icon actually has three states:
    * Visible: means that the column is visible on the screen.
    * Not visible: means that the column will be hidden.
    * Greyed out: means that parent column is not visible, but if it was, the current column would be visible.
For example, in the figure below, the eye for `Layer 9` is greyed out because `Layer 5` is hidden.

[[images/design/organizing-columns/organizing-columns-hierarchy.png|center|frame|Example of a greyed out eye icon]]

### Behavior for reordering columns
To reorder columns, the user can drag the columns up or down.
When the user starts dragging a column, a line appears (see figure below) to show where the column will be moved if the user releases the mouse.

[[images/design/organizing-columns/organizing-columns-drag.png|center|frame|Screenshot of AI layer reordering toolbar]]

This command creates a JSON document containing the input data for the Information Extraction service. 
The JSON document consists of an array of objects. 
Each object has a `rowHash` attribute, a Karma generated hash id for the worksheet row containing the text and a `text` attribute, which contains the text where we want to run extraction:
```
[
	{
		rowHash: "5f0266c4c326",
		text: "... Berninghaus attended the Saint Louis School of Fine Arts at night. ..."
	}
	,
	{
		rowHash: "c326b9a1ef9e",
		text: "Paris was where the 20th century was. ... attributed to Gertrude Stein prove apocryphal ..."
	}
	,
	{
		rowHash: "1ef9e39cb78c3",
		text: "The daughter of a furniture manufacturer, Anni Albers (Fleischmann) was born in Berlin. ..."
	}
]
```

