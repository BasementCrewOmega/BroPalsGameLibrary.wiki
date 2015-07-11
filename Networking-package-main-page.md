This page describes the networking package and how to use its members.

### A Server and its Clients

SimpleGameLibrary currently only supports the Client / Server model for networking, with messages being sent as character strings. Usually 1 program runs as the server, while many other separate programs run as clients to that server.

The job of the server is to accept new clients, to broadcast messages, and to listen to messages sent by those clients; it will not keep track of any client that is no longer connected to it. A client needs to listen to messages sent to it by the server and to send messages to the server.

### The Server

What the meaning of those messages are is very application dependent, so you usually you want to make a new "message handler" for each of those specific cases. To do that here, you would make classes that implement `ServerMessageHandler` and `ClientMessageHandler`:

    public class MyServerMessageHandler implements ServerMessageHandler {
    
        /* handleMessage is called whenever the server gets a message 
               from the client */
        @Override
        public void handleMessage( 
            Server server,  //The server that is receiving the message
            ClientHandler handler, //The client handler that received the message
            String message //The message itself
            ) {
            /* Implement server-side message parsing and interpreting here */
        }
    }

Once you have your `ServerMessageHandler`, you can create a Server that uses that message handler function by doing

    int port = 22222;
    Server server;
    try {
        server = new Server(port, new MyServerMessageHandler());
    } catch(IOException e) {
        ErrorLogger.println("Unable to open server: " + e);
    }

This opens a server on port 22222. To have the server start listening for client connections, do

    server.startServer();

### The Client

Now that the server is running, a client can connect to it and engage in communication with it, but first you need to make a `ClientMessageHandler` to implement the client side of the message handling. Here, `handleMessage` is called whenever the server sends a message to the client.

    public class MyClientMessageHandler implements ClientMessageHandler {
        
        /* handleMessage is called whenever the client gets a message 
               from the server */
        @Override
        public void handleMessage(
            Client client, //The client that received the message
            String message //The message itself
            ) {
            /* Implement client side message parsing and interpretation here */
        }
    }

Inside of a separate program, you can make a new Client with the IP address of the device that is running the server. The device running the server may need to port forward, so that its router can route outside request to that device.

When everything is good to go, connect to the server on the client side program by doing

    import java.net.InetAddress;
    ...
    
    int port = 22222; //The port on the client side needs to match the port on the server side
    Client client = new Client(
        InetAddress.getByName("111.222.3.444"), /* Using java.net.InetAddress objects to represent the 
                                      address of the server */
        port,
        new MyClientMessageHandler()
    );
    //To have the client engage in communication with the server, use
    client.listenToServer();
    //This actually starts a new Thread, so code can come after this

For a more detailed and complete source about networking in Java, go to the [java.net](http://docs.oracle.com/javase/7/docs/api/java/net/package-summary.html) package and [The Java Tutorial](http://docs.oracle.com/javase/tutorial/networking/index.html)'s discussion of networking.