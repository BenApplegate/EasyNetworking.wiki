# Creating A Client
***
1. Make sure to add the library as a reference to your C# project
2. Include a using tag to the library at the top of any classes that use it
```csharp
using com.benjaminapplegate.EasyNetworking;
```
3. Create an instance of the EasyClient class, it is recommended to make it accessible to other classes in your project so you can send messages to the server from anywhere in your project.

```csharp
public static EasyClient client

static void Main(string[] args){

    client= new EasyClient(serverIp, port);

}
```
The `serverIp` property specifies the IP adress of the server to connect to and the `port` property specifies the port that the server is hosted on.

4. Define what happens when the client receives a packet.

Every packet in this library has a type attached to it, when a packet is sent, the client or server specifies what type it is. On our client we define a function that gets called whenever a specific type of packet is received

```csharp
public static EasyClient client

static void Main(string[] args){

    client = new EasyClient(serverIp, port);
    client.AddPacketHandler(packetType, handlerFunction);

}

public static void handlerFunction(Packet packet){
    //handle data here
}
```
The `packetType` parameter is an integer that is the type of packet the server sent, these are defined by the server that sent the packet. The `handlerFunction` parameter is a delegate to a function that takes a the packet as a parameter. We will cover Reading and Writing to and from a packet later in this tutorial.
5. Connect to the server
```csharp
public static EasyClient client

static void Main(string[] args){

    client = new EasyClient(serverIp, port);
    client.AddPacketHandler(packetType, handlerFunction);
    client.ConnectToServer();
}
```
6. Disconnect the client
```csharp
public static EasyClient client

static void Main(string[] args){

    client = new EasyClient(serverIp, port);
    client.AddPacketHandler(packetType, handlerFunction);
    client.ConnectToServer();
    while(condition){
        //Code to run while the client is connected to the server
    }
    client.Disconnect();
}
```
***
# Sending a Packet to the server

```csharp
client.SendPacketToServer(packet);
```
This function sends the specified packet to the server.


***
# Handling Connections

## Handling a successful connection
```csharp
public static EasyClient client;

public static void OnClientConnection(){
    //Handle client connection
}

static void Main(string[] args){

    client= new EasyClient(serverIp, port);
    client.SuccessfulClient= OnClientConnection;
    client.ConnectToServer();
}
```
The `SuccessfulClient` variable on the client class holds a delegate to a function that gets called when the client successfully connects to the server. 

## Handling a failed connection
```csharp
public static EasyClient client;

public static void OnClientFailedToConnect(){
    //Handle client connection
}

static void Main(string[] args){

    client= new EasyClient(serverIp, port);
    client.FailedClient= OnClientConnection;
    client.ConnectToServer();
}
```
The `FailedClient` variable on the client class holds a delegate to a function that gets called when the client fails to connect to the server
***
# Reading and Writing to a packet

The packet class has simple functions to read and write most primitive objects, these include:
* `int`
* `float`
* `double`
* `bool`
* `char`
* `short`
* `long`
* `string`

The read functions return the datatype specified by reading that data from the packet, and then preparing the packet to read the next data in the packet. Note that packets must be read in the order in which they were written, For Example: if a string was written into a packet and then an int, you should not read an int then a string, you must read the string first and the int second.

The write functions do not return anything and they take the data to be written as a parameter.
### Examples
Reading an integer
```csharp
int something = packet.ReadInt(); 
```

Writing a string
```csharp
packet.WriteString("Text to write");
```

***
### See the [Example Program](Example-Program) to see a fully functional server and client that makes use of all these features