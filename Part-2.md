Anna Sokolova
Gossip protocol part 2

1.	Did new messages eventually end on all the nodes that were connected?
At first they did not, but then I fixed some bugs in my server-side application and they did. I think in theory some nodes may form distinct and separate clusters and thus not all messages would be delivered to all nodes, but I did not observe it.
2.	Were the messages displayed in the same order on each node? Why or why not?
At first they were, but that was probably coincidental because we did not run many nodes. When I programmatically added more nodes, I caught a case with messages being displayed in different order. It happened because depending on the structure of the graph of all nodes and how they are connected (which ones are peers and which ones are not), a path from the node that started gossip and the node that we are looking at can vary in length. So if node A starts a gossip and a second later node B starts a gossip, node C with same length path to A and B may display them in order, but node D with a much longer path to A may get B first and display B then A.
3.	Why does disconnecting a node from the network temporarily not result in gaps in the messages seen at that node?
Because all its peers will still try to send the updates when it’s back online, and through Want message it can be determined how much the node “missed” since last exchange.
4.	Describe, in a paragraph or two, how you could use the basic scheme implemented here to add failure detection to the system using a reachability table.
In this scenario, servers in the table are nodes. Instead of sending out gossip a node would simply periodically try to send a request and receive a response from its peers. Each server can note when it cannot reach one of its peers in the table. If two or more servers agree that a server is unreachable, it is marked so (to avoid broken servers marking all their peers broken). When the server is back up, one of its peers would be able to reach him and mark so in the table.
5.	Describe how you would use the system built in this lab to disseminate Foursquare checkin data so that a group of people could know where the others are based on their Foursquare checkins.

Just send the new checkin data to all Foursquare “friends”, in this scenario the checkin is the gossip and friends are peers.
