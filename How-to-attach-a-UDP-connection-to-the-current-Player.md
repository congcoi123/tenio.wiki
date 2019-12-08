You can make a UDP request, and free to handle it in the server. But as you know, a UDP connection is untrusted and unorder connection, so in TenIO it's treated as a sub connection. This means you must create your own TCP connection first and upgrade this connection to become a Player. After that, you can attach a UDP connection to this new player.
With 2 connections now you can use TCP to ensure your message should be transfer completed or use UDP for quick message transmission.
For example: 
* Use a TCP connection to sends and receives text messages in the chat room.
* Use a UDP sub-connection to sends one entity's position's data from the server to one client.
