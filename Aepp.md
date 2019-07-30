When a webpage is opened the extension is injecting an Aepp object in it. With this object you can comunicate with the extension - send AE, calling contract methods, etc
In order for a webpage (assuming but not limited to decentralized application) wants to interact with the waellet extension it needs to perform 2 steps.
1. First the page should ask the user for confirmation and authorization of the connection.
Example call for connection authorization:
`Aepp.request.connect()`