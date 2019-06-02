If you want to use the application, you might have to create a server alias.

This alias should be called "localhost\SQLExpress"

This can be done using the SQL Server Configuration Manager.

### Enable TCP/IP
Enable the TCP/IP protocol of the SQL Server Network Configuration

It is located under SQL Server Network Configuration -> Protocols for [name of your server] -> TCP/IP

### Restart the Server
Under SQL Server Services you can Restart the server.

### Write down the Port
Once the server is restarted, you can get the IP address.

It is located under SQL Server Network Configuration -> Protocols for [name of your server] -> TCP/IP

Under the IP Addresses tab you can find IPAll -> TCP Dynamic Ports IPAll

Write this value down. (Port number)

### Adding the alias
Now you can add the alias using this value.

Go to the SQL Native Client -> Alias section and add a new one.

Fill in:

* Alias name: localhost\SQLExpress

* Port number: [The value you wrote down]

* Protocol: TCP/IP

* Server: [The name of your server]

And then save it.
