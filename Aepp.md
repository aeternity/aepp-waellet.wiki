When a webpage is opened the extension is injecting an Aepp object in it. With this object you can comunicate with the extension - send AE, calling contract methods, etc
In order for a webpage (assuming but not limited to decentralized application) wants to interact with the waellet extension it needs to perform 2 steps.
1. First the page should ask the user for confirmation and authorization of the connection.
Example call for connection authorization:

`Aepp.request.connect()`

Result (promise):

if connection is canceled:

```
{
	error: {
		code: 1
		data: {request: {}}
		message: "Connection canceled"
	},
	id: "0effd9f9-0521-4788-9818-ed7d86b0d9b2",
	jsonrpc: "2.0",
	method: "aeppMessage",
	resolve: true
}
```

if connection is established:
```
{
	id: "452d74d1-a25f-4635-b497-6b5165714108",
	jsonrpc: "2.0",
	message: "Connection established",
	method: "aeppMessage",
	resolve: true
}
```