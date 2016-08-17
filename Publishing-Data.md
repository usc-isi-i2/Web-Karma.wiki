### Karma can publish the modeled data as **RDF** and as **JSON-LD**

# Publishing Data as RDF
To publish the data as RDF, click on the worksheet title, and from the dropdown menu, select `Publish` -> `RDF` as shown below:

[[images/publish-rdf-1.png|center|frame|]]

This brings up the Publish RDF Dialog

[[images/publish-rdf-2.png|center|frame|]]

 and you can either create a "New Context" or Use an existing context from the dropdown. If Creating a new Context, you would need to provide the URI for the context.
There is an option to either replace existing data in the context or to Append to it. You can also select to "Add Inverse Properties" to the RDF. Click "Publish" once done.
This will publish the RDF to the OpenRDF Store (Link at the top right corner of the Karma page) and provide a link "RDF" next to the worksheet title to view the triples
[[images/publish-rdf-3.png]][[images/publish-rdf-4.png]]

#Publishing Data as JSON-LD
To publish the data as JSON-LD, click on the top/root class from the model.
[[images/publish-json-1.png]]

It opens up the dialog for the selected class as shown below
[[images/publish-json-2.png]]

Click on the `Export JSON` button on the left. This brings up another dialog to select if you wish to use a 'Context' and how it should create or use it. The context links object properties in a JSON document to concepts in an ontology. It is useful for converting the full URIs into short JSON property names.
[[images/publish-json-3.png]]

You can select to Use a Context, and if already have a context, you can enter its URL or "Upload" it. If you do not have a context, you can select the option to "Use @context from model". This will create a default context from the model and publish both the context and the model. After making the selections, click on "Submit".
Karma will then publish the Context and the JSON-LD and the links for both will appear in the worksheet title menu as shown below
[[images/publish-json-4.png]]

Below is the context that gets generated from the model:
[[images/publish-json-5.png]]

and the corresponding JSON-LD:
[[images/publish-json-6.png]]


