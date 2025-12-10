let's say so many users accessing my application, all these users sending request to my application and I have only one server and the request time takes more and burden will increase to the server. If we deploy our application in single server then that single is responsible to handle all the request

if too many requests comes at a time then burden will increase on server. If burden increased server may not handle, request processing will take more time, users need to wait for response, server might crash and we will lose customers and business

To overcome these problems, we will use load balancer.

**Load Balancing** is the process of distributing load to multiple servers.

Application with load balancer: Means we run this same Appn in multiple servers. for all these servers to distribute the load we have to create load balancer.
End users req will be received by load balancer.
Load balancer will distributed the load to servers in round robbin fashion means 1st req should go to 1st server, 2nd req should go to 2nd server,.. 
If any one server got crashed still req will be handled by other servers which are up and running. 
req runs in multiple instances means multiple servers

run as config: select appn->select vm argument -> -D.server.port=9090 click apply and run