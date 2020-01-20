The Client is a Maven build executable Jar in Command Line
Move to the Client Folder and package the jar with _mvn clean package_
To execute the Jar you must at least have java 1.8 installed
It creates a fat Jar that can be executed with: _java -jar Client-jar-with-dependencies.jar_

After you run the Jar in a command line you get a set of commands you can use on the client.
* c: Imports the Netflix Movie Dataset into Memory of the Client to upload it later completely or bit by bit
* x: Exit the Program
* u: Set the base Url, the default Url is _http://localhost:8080/Worker_ (For testing without the Server and only Workers)
* p: Ping the set URL and display the responded Status Code
* i: Insert a key-value Set from the imported CSV File. After pressing Enter, enter the index you want to insert
* s: Searches a key in the Database. After pressing Enter, enter the key to search for the corresponding value

The Endpoint the Client uses should Consume multipart/form-data on insert(POST) and search(POST). The endpoints should be reachable to url + /insert for insert and url + /search for search