# Send Data

- [Send Data](#send-data)
	- [Goal](#goal)
	- [Satisfaction](#satisfaction)
	- [Pre-conditions](#pre-conditions)
	- [Basic Flow](#basic-flow)
	- [Sub Flows](#sub-flows)
	- [Post-conditions](#post-conditions)
	- [Exceptions](#exceptions)

## Goal

The system sends a http request to the main server with a payload containing the sensor data.

## Satisfaction

- [x] This satisfies the requirement of a node being able to read sensor data.
- [x] This satisfies the requirement of a node being able to upload sensor data to a Sentinel.

## Pre-conditions

- The sensors are properly wired.
- The Node is connected to the internet
- The Node is configured with a live Sentinel.

## Basic Flow

1. The Node reads sensor data & sends it to the HTTP module.
2. The HTTP module packages the senor data into a request.
3. The HTTP module sends the request to the Sentinel.

## Sub Flows

**N/A**

## Post-conditions

- The sensor data is successfully sent to the main server.
- The main server confirms that the data was successfully stored into the database.

## Exceptions

**Alternate Flow:** Cannot read sensor data
1. If at 1 in [Send Data](#basic-flow). The system failed to read sensor data.
2. The Node logs the time, date and the error type.

**Alternate Flow:** No connection to server
1. If at 2 in [Send Data](#basic-flow). The system failed to connect to the Sentinel.
2. The Node logs the time, date and the error type.