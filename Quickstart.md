# Wittgenstein Quickstart

This tutorial will show you how to implement your own protocol and test different scenarios by leveraging the simulators tools and existing setup such as: 
* You will be able to create a network and 
* Specify the number of nodes in the network, 
* Whether or not the nodes are byzantine.
* Partition the network
* Use different distributions or data for latency 
* Run Conditional or Periodic tasks upon message receive
* Setup byzantine nodes and define their behaviour

During this tutorial you will learn how to implement a new Protocol by defining the message exchange between nodes, create specialized nodes and run the network for a specified time.

## Creating a New Protocol

You can add a new protocol by adding a new class in the following path:

`wittgenstein/src/main/java/net/consensys/wittgenstein/protocol`

Once you are in this folder you can add your NewProtocol which should start like:
` public class NewProtocol implements Protocol{
.
.
.
}`
