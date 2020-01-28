# Biome Node

- [Biome Node](#biome-node)
	- [Outline](#outline)
	- [Getting Started](#getting-started)

## Outline

Ecosphere Sentinel is a clustered environment monitoring software suite. The software suite consists of two modules. The node cluster (set of Ecosphere Nodes) & the mothership (The ecosphere sentinel). Each Node in the cluster should send data to the *Sentinel* on a specified interval. The Sentinel packages the recived data to provide a simple API service.

- **Ecosphere Sentinel** is the mothership & controller for the software suite. An overview of Sentinel's requirements are as followed:
  - The Sentinel should be able to recive data from Nodes & save them in a persisten manner.
  - The Sentinel should provide an open API service to it's data.
  - The Sentinel should be able to request the status of a Node, additionally configuring & controlling it.
- **Ecosphere Node** is a continuous environment monitoring and uplinking service. An overview of Node's requirements are as followed:
  - The Node should be able to register with an Sentinel & giving it administration access.
  - The Node should be able to read data from sensors attached to the system & send them to it's registerd Sentinel.

## Getting Started
For getting started with development checkout the [specifications & design document overview](Overview)