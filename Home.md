## Used Hashing Function

For a distributed Database Storage we need a fast and randomized Hash Function for the Data Keys and the IP Addresses of our Servers/Buckets. We decided on the FNV Hash since its very easy to implement and generates nearly unique Hashes from similar String. For our Consistent Hashing Approach we need a Hash Function that can generate a high dispersion from similar Strings like our Docker Server Names (Worker1, Worker2, etc.)

