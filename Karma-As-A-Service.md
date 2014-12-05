Karma can be installed to run as an RDF Generation REST Service. The detailed REST API is available [here](https://github.com/usc-isi-i2/Web-Karma/blob/master/karma-web-services/web-services-rdf/README.md).

To run Karma as a service:

* Compile karma

From the root folder of karma, execute:
``` 
mvn clean install 
```

* Run Karma RDF Generation Service
```
cd karma-web-services/web-services-rdf
mvn jetty:run
```

or to run it on a different port, say 9999:
```
mvn -Djetty.port=9999 jetty:run
```