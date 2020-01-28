# Biome Eye

- [Biome Eye](#biome-eye)
	- [Outline](#outline)
	- [Getting Started](#getting-started)

## Outline

Ecosphere Sentinel is a modularised environment monitoring system. The Ecosphere Sentinel is a connection of nodes (called Biome Nodes). Each Node is modulated as a set by two pieces of software the "Biome Eye" and the "Biome Link".

- **Biome Eye** (part of the Ecosphere Sentinel suite) is a continuous environment monitoring system. Environment monitoring system. The software collects data from various sensors attached to the system. The data is then streamed from the system allowing other processes on the system to read the data it gathers.
- **Biome Link** is the connection between the *eye* and the *sentinel*. The sentinel catches the streamed data from the *eye* and sends the data with a request to the *sentinel* on a specified interval.
- **Ecosphere Sentinel** is the main server & controller for the software suite. The sentinel receives data from *biome nodes*. The data is packaged in an organized manner & stored into a database. In addition to providing a organized storage manner the *sentinel* is an open API service. The Sentinel should be able to grab data sets and output them in an packages & organised manner.

## Getting Started
__**Documents of intrest**\_\_
- [Specifications](Specifications)
- Design
  - [API](API)
  - [System](System)