### Import

<code> >> from cobwebiot import server

### TCP server

Setup local host ip address and port:

<code> >> HOST, PORT = 'localhost',9999 </code>

Setup server module

<code> >> tcp_server = server.TCPserver(HOST, PORT, handler)</code>

Start server

<code> >> tcp_server.start() </code>