### Import 

<code> >> from cobwebiot import client

### TCP client

Add host ip address and port

<code> >> HOST, PORT = 'localhost', 9999 </code>

Setup client module

<code> >> tcp_client = client.TCPclient(HOST, PORT) </code>

Connect

<code> >> tcp_client.connect() </code>

Send

<code> >> tcp_client.send("Hello World!") </code>