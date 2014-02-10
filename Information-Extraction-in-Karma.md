This page presents the design to support information extraction in Karma. Suppose the user loads a worksheet that contains a column with text data, such as the biographies of artists.
[[images/design/info-extraction-01.png|center|frame|Sample dataset with a text field]]

###Invoking Information Extraction
To extract entities, the user invokes the Information Extraction command:
[[images/design/info-extraction-02.png|center|frame|Invoking the information extraction service]]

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