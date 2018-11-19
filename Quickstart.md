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

` wittgenstein/src/main/java/net/consensys/wittgenstein/protocol `

Once you are in this folder you can add your New Protocol **PingPong** which should start like:

` public class PingPong implements Protocol{
.
.
.
}`

You will also need to define your custom nodes in a separate class as follows

 class PingPongNode extends Node{
     int messagesReceived;
     PingPongNode(){
         super(nb);
     }

Within the custom node class you have to define the node behaviour:

      void onPing(PingPongNode from){
        network.send(new Pong(), this, from);
        }

        void onPong(PingPongNode from) {
            messagesReceived++;
        }

You can then add as many nodes as needed by calling: 

 `  network.addNode(new PingPongNode());  ` 

## Defining Message exchange

You need to set the actions triggered by messages which are specific to your protocol as such:

 ` static class Ping extends Network.Message<PingPongNode> {
        @Override
        public void action(PingPongNode from, PingPongNode to) {
            to.onPing(from);
        }
    } `
