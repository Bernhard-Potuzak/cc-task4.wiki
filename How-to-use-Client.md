The Client is a Maven build executable Jar in Command Line
Move to the Client Folder and package the jar with _mvn clean package_
To execute the Jar you must at least have java 1.8 installed
It creates a fat Jar that can be executed with: _java -jar Client-jar-with-dependencies.jar_

The Endpoint the Client uses should Consume multipart/form-data on insert(POST) and search(POST). The endpoints should be reachable to url + /insert for insert and url + /search for search