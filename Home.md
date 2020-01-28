## Used Hashing Function

For a distributed Database Storage we need a fast and randomized Hash Function for the Data Keys and the IP Addresses of our Servers/Buckets. We decided on the FNV Hash since its very easy to implement and generates nearly unique Hashes from similar String. For our Consistent Hashing Approach we need a Hash Function that can generate a high dispersion from similar Strings like our Docker Server Names (Worker1, Worker2, etc.)

## Worker

The Worker acts as a Buckets/Server for our Consistent Hashing Circle. Each ist wrapped in a Container Image that is run on a seperate volumne to save the Database to Disk and not get lost. For persisting the Data on the Volume we use MapDb (http://www.mapdb.org/) to have an easy to use Key-Value Store. The Value we save is always a JSON which contains all the data corresponding to the given key. For our example Database, the Netflix Movies, the key is the Id of the Movies. Their descreption fields are orderen in a JSON and sending as String to the Key-Value Store. With this we can use any kind of data we want to insert. 
The Worker handles four Endpoints. The Request are Multidata/Form encoded with k and v as Key and v as the JSON Data
- Search(k)
- Insert (k,v)
- Delete (k)
- Range (k1, kw)
- ping ()

Search(k) searches for a specific item in the Database and returns if it has found anything. Returns an empty JSON if the key does not exists

Insert(k, v): Inserts a new Key-Value to the DataStore. Overrides the the old value if the key already exists

Delete (k): Deletes a key and the corresponding value

Range (k1, k2): Searches for Strings that lies lexiconically between k1 and k2

ping(): Checks if the Container is still running. Returns a simple 200 if the Server is up and running. This is used to get sure that all Buckets are active and die Client can interact with the System

