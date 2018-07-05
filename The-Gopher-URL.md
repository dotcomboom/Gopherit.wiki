A typical Gopher URL looks like this:
`gopher://gopher.floodgap.com:70/1/gopher/`

It starts with `gopher://`, which tells the client that the gopher protocol is being used. If it's not present, Gopherit and most gopher clients assume it.

Next is the server, which is the `gopher.floodgap.com:70` part. This tells where the server is (this example is a domain name, but it can be an IP address as well) and what port it is listening on. Gopherit and most gopher clients assume this is 70 if it's not given.

After the server is not the path, but the item type, contrary to HTTP and other protocols. This tells of what type of resource the client is trying to retrieve. Gopherit assumes it is `1`, or a directory, if this isn't present. Other item types include `0` for text file and `9` for a generic binary file.

Now, it is the path on the server to the resource. The example requests for the `gopher` directory.