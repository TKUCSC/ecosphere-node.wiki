# Send Authorization

- [Send Authorization](#send-authorization)
	- [Goal](#goal)
	- [Satisfaction](#satisfaction)
	- [Pre-conditions](#pre-conditions)
	- [Basic Flow](#basic-flow)
	- [Sub Flows](#sub-flows)
	- [Post-conditions](#post-conditions)
	- [Exceptions](#exceptions)

## Goal

The system sends an authorization token to the Sentinel. The token allows the Sentinel to configure the Node.

## Satisfaction

This satisfies the  node being able to be confgured by a valid authorization key, and the node being able to send a authorization key.

## Pre-conditions

- The Sentil
- The node is configured with a Sentinel to upload data to.

## Basic Flow

1. The Node reads & packaged the sensor data.
2. The Node sends the sensor data to the Sentinel.

## Sub Flows

**N/A**

## Post-conditions

- The sensor data is successfully sent to the main server.
- The main server confirms that the data was successfully stored into the database.

## Exceptions


**Alternate Flow:** Cannot read sensor data
1. If at 1 in [Send Data](#basic-flow). The system was not able to read sensor data.
2. The Node sends an error log to the Sentinel.

**Alternate Flow:** No connection to server
1. If at 2 in [Send Data](#basic-flow). The system was not able to connect to the Sentinel
2. The Node logs the error locally.
3. The Node attempts to send the Node data 2 more times.
4. If the Node successfully sends the data to the Sentinel, the node sends the error log.
5. If the Node is not able to connect, the Node cancels the request.