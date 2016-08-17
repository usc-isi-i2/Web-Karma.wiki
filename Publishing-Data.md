Karma can publish the modeled data as RDF and as JSON-LD

# Publishing data as RDF
To publish the data as RDF, click on the worksheet title, and from the dropdown menu, select `Publish` -> `RDF` as shown below:

[[images/publish-rdf-1.png|center|frame|]]

This brings up the Publish RDF Dialog

[[images/publish-rdf-2.png|center|frame|]]

 and you can either create a "New Context" or Use an existing context from the dropdown. If Creating a new Context, you would need to provide the URI for the context.
There is an option to either replace existing data in the context or to Append to it. You can also select to "Add Inverse Properties" to the RDF. Click "Publish" once done.
This will publish the RDF to the OpenRDF Store (Link at the top right corner of the Karma page) and provide a link "RDF" next to the worksheet title to view the triples
[[images/publish-rdf-3.png]][[images/publish-rdf-4.png]]


# Generating Context From Model
We want to support @context feature in JSON-LD, since the full URI will be too long. 
## Steps to generate @context from model
```
cd karma-offline
mvn exec:java -Dexec.mainClass="edu.isi.karma.rdf.GenerateContextFromModel" -Dexec.args="
--modelpath <path-to-model-file>
--outputfile <optional, output-file-name>
" -Dexec.classpathScope=compile
```
### Examples using language-context.json and language-model-1.txt from karma-step-by-step 
```
cd karma-offline
mvn exec:java -Dexec.mainClass="edu.isi.karma.rdf.GenerateContextFromModel" -Dexec.args=" \
--modelpath language-model-1.txt \
--outputfile language-context.json \
" -Dexec.classpathScope=compile
```
#### Sample output
```
{"@context": {
    "a": "@type",
    "prefLabel": {"@id": "http://www.w3.org/2008/05/skos#prefLabel"},
    "Concept": {
        "@type": "@id",
        "@id": "http://www.w3.org/2008/05/skos#Concept"
    },
    "url": "@id"
}}

```


# Offline RDF Generator
## Generate RDF from File
```
cd karma-offline
mvn exec:java -Dexec.mainClass="edu.isi.karma.rdf.OfflineRdfGenerator" -Dexec.args="--sourcetype 
<sourcetype> --filepath <filepath> --modelfilepath <modelfilepath> --sourcename <sourcename> --outputfile <outputfile> --jsonoutputfile<outputJSON-LD>" -Dexec.classpathScope=compile
```

Valid argument values for sourcetype are: CSV, JSON, XML. Also, you need to escape the double quotes that go inside argument values. Example invocation for a JSON file:
```
cd karma-offline	
mvn exec:java -Dexec.mainClass="edu.isi.karma.rdf.OfflineRdfGenerator" -Dexec.args="
--sourcetype JSON 
--filepath \"/Users/shubhamgupta/Documents/wikipedia.json\" 
--modelfilepath \"/Users/shubhamgupta/Documents/model-wikipedia.n3\"
--sourcename wikipedia
--outputfile wikipedia-rdf.n3
--jsonoutputfile wikipedia-rdf.json" -Dexec.classpathScope=compile
```
## Generate RDF from Database
To generate RDF of a database table, go to the top level Karma directory and run the following command from terminal:
```
cd karma-offline
mvn exec:java -Dexec.mainClass="edu.isi.karma.rdf.OfflineRdfGenerator" -Dexec.args="--sourcetype DB
--modelfilepath <modelfilepath> --outputfile <outputfile> --dbtype <dbtype> --hostname <hostname> 
--username <username> --password <password> --portnumber <portnumber> --dbname <dbname> --tablename <tablename> --jsonoutputfile<outputJSON-LD>" -Dexec.classpathScope=compile
```
Valid argument values for `dbtype` are Oracle, MySQL, SQLServer, PostGIS, Sybase. Example invocation:
```
cd karma-offline
mvn exec:java -Dexec.mainClass="edu.isi.karma.rdf.OfflineRdfGenerator" -Dexec.args="
--sourcetype DB --dbtype SQLServer 
--hostname example.com --username root --password secret 
--portnumber 1433 --dbname Employees --tablename Person 
--modelfilepath \"/Users/shubhamgupta/Documents/db-r2rml-model.ttl\"
--outputfile db-rdf.n3
--jsonoutputfile db-rdf.json" -Dexec.classpathScope=compile
```

## Other arguments
```
--outputbloomfilter <output-bloomfilter-file-name>: the output file name of generated bloomfilter
--baseuri <URI>: specifies the base URI
--contextfile <path-to-@context-file>: the template file @context for JSON-LD generation
```
You can do `mvn exec:java -Dexec.mainClass="edu.isi.karma.rdf.OfflineRdfGenerator" -Dexec.args="--help"` to get information about required arguments.

### Examples using @context to generate JSON-LD, using language-context.json and language-model-1.txt from karma-step-by-step
```
cd karma-offline
mvn exec:java -Dexec.mainClass="edu.isi.karma.rdf.OfflineRdfGenerator" -Dexec.args=" \
--sourcetype json \
--sourcename language.json \
--filepath language.json \
--modelfilepath language-model-1.txt \
--outputfile language.ttl \
--jsonoutputfile language_output.json \
--contextfile language-context.json \
" -Dexec.classpathScope=compile
```
#### Sample output
```
[
{
    "@context": "file:/Users/Frank/Web-Karma/karma-offline/language-context.json",
    "a": "Concept",
    "prefLabel": "Ojibwa language",
    "url": "thesauri/language/ojibwalanguage"
},
{
    "@context": "file:/Users/Frank/Web-Karma/karma-offline/language-context.json",
    "a": "Concept",
    "prefLabel": "Undetermined",
    "url": "thesauri/language/undetermined"
},
{
    "@context": "file:/Users/Frank/Web-Karma/karma-offline/language-context.json",
    "a": "Concept",
    "prefLabel": "Russian language",
    "url": "thesauri/language/russianlanguage"
},
{
    "@context": "file:/Users/Frank/Web-Karma/karma-offline/language-context.json",
    "a": "Concept",
    "prefLabel": "Siksika language",
    "url": "thesauri/language/siksikalanguage"
},
{
    "@context": "file:/Users/Frank/Web-Karma/karma-offline/language-context.json",
    "a": "Concept",
    "prefLabel": "English language",
    "url": "thesauri/language/englishlanguage"
},
{
    "@context": "file:/Users/Frank/Web-Karma/karma-offline/language-context.json",
    "a": "Concept",
    "prefLabel": "German language",
    "url": "thesauri/language/germanlanguage"
},
{
    "@context": "file:/Users/Frank/Web-Karma/karma-offline/language-context.json",
    "a": "Concept",
    "prefLabel": "Kiowa language",
    "url": "thesauri/language/kiowalanguage"
},
{
    "@context": "file:/Users/Frank/Web-Karma/karma-offline/language-context.json",
    "a": "Concept",
    "prefLabel": "Dakota language",
    "url": "thesauri/language/dakotalanguage"
}
]
```