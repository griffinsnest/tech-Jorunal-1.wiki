## How to configure RIP routes

***

To configure a RIP route is rather simple to do. First,  you must open the CLI menu because we will be using exclusively CLI commands to set up these routes. Next, make sure the router is in the terminal RIP configuration mode, by enabling the router with **enable**, then set it into configuration mode with **config t** commands, and finally enabling it with the **router rip** command to get into the RIP configuration mode of the router. While there make sure the RIP configuration is set to the 2nd version with the command **version 2**. Finally to set the RIP to broadcast the networks of the router, simply use the command **network (network address)**. Configuring RIP involves enabling it on the router and declaring which of the directly connected networks should be advertised. This means that the networks imputed will be advertised and known to all connected subnets in the overall network. Note that it may take a few pings/PDUs to fail in getting the requested destination before the network tables get the network addresses saved and working properly.

## how to show the routes of a given network

***

To see each router's routes to other networks is a pretty simple task. Firstly, on each Router type "exit" to leave both RIP and terminal config modes, then run the following command **show ip route**. This will show you the routing table of the router and the network as a whole, with the RIP connections being labeled with an **R** so you know which connections are the ones RIP made automatically through its broadcasts.

