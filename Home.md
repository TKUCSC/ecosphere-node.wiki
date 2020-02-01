# Biome Node

- [Biome Node](#biome-node)
	- [Outline](#outline)
	- [Getting Started](#getting-started)

## Outline

Ecosphere Sentinel is a clustered environment monitoring software suite. The software suite consists of two modules. The node cluster (set of Ecosphere Nodes) & the mothership (The ecosphere sentinel). Each Node in the cluster should send data to the *Sentinel* on a specified interval. The Sentinel packages the recived data to provide a simple API service.

- **Ecosphere Sentinel** is the main server for the node cluster. The Sentinel is a controller & provides an API service for public applications to interface. An overview of Sentinel's requirements are as followed:
  - The Sentinel should be able to register a Node and it's access point.
  - The Sentinel should have an access point in which to recive sensory data from Nodes.
  - Data received from Nodes should be saved in a persistent manner. 
  - The Sentinel should be able to request the status of a Node, additionally configuring & controlling it.
- **Ecosphere Node** is a continuous monitoring and uplinking service. Nodes poll enviroment data (pressure, temperature, and humidity) then uploades it to the main server. An overview of Node's requirements are as followed:
  - The Node should be able to register with the Sentinel it's access point.
  - The Node should be able to send an authorization acces key.
  - The Node should be able to be configured by a valid authorization acces key.
  - The Node should be able to read sensor data from hardware modules.
  - The Node should be able to send sensor data it reads.

## Getting Started
For getting started with development checkout the [requirements & specifications overview](Overview)