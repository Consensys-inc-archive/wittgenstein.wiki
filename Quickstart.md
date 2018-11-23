# Wittgenstein Quickstart

This tutorial will show you how to implement your own protocol and test different scenarios by leveraging the simulators tools and existing setup such as: 
* You will be able to create a network and 
* Specify the number of nodes in the network, 
* Whether or not the nodes are byzantine.
* Partition the network
* Use different distributions or data for latency 
* Run Conditional or Periodic tasks upon message arrival
* Setup byzantine nodes and define their behaviour

During this tutorial you will learn how to implement a new Protocol by defining the message exchange between nodes, create specialized nodes and run the network for a specified time.

## Creating a New Protocol

To add a new protocol go to the following path:

```java
 wittgenstein/src/main/java/net/consensys/wittgenstein/protocol 
```

Once you are in this folder you can add a new class for your New Protocol, in this case we will call it **PingPong** and the class should implement the **Protocol** interface:


```java
public class PingPong implements Protocol{...}
```
For every new protocol you create you will need to have,
* An initialization method, where nodes are added called **void init()**,
* A method that allows you to copy the protocol, **Protocol copy()**,
* And you will need to setup your network with any specifications needed **Network<?> network();**

## Creating Protocol Specific Nodes

Inside your protocol class you can define your custom nodes by extending the **Node** class, like in the following example: 
```java
 class PingPongNode extends Node{
     int messagesReceived;
     PingPongNode(){
         super(network.rd,nb);
     }
```
You will have to define the node behaviour inside the custom node class, you can add as many methods as needed, the following is an example of hot to react upon receiving a Ping from a node:
```java
  void onPing(PingPongNode from){
    network.send(new Pong(), this, from);
   }

  void onPong(PingPongNode from) {
     messagesReceived++;
  }
```
And you will have to define the position of the nodes in the network, which can be setup random or with specified coordinates. The following example shows the random position setup:
```java
private final Node.NodeBuilder nb = new Node.NodeBuilderWithRandomPosition();
```
## Setting Up Nodes Your Nodes In The Network:

To add any given number of nodes you can use the following code bit and adjust to the number of nodes needed, which implements the **init()** methods as specified by the Protocol interface: 

 ```  java
  @Override
  public void init() {
    for (int i = 0; i < 1000; i++) {
      network.addNode(new PingPongNode());
    }
  }
```

## Defining The Network

For your protocol to run you need to create the network in which it will run and define the type of nodes that will participate in the network:
```java
private final Network<PingPongNode> network = new Network<>();
@Override
  public Network<PingPongNode> network() {
    return network;
  }

```
## Defining Message exchange

You need to set the actions triggered by messages which are specific to your protocol as such:
```java
  static class Ping extends Network.Message<PingPongNode> {

        @Override
        public void action(PingPongNode from, PingPongNode to) {
            to.onPing(from);
        }
    } 
```
For a complete version of this example go to the Protocol folder and find the PingPong Class.