# Send Logs

- [Send Logs](#send-logs)
	- [Goal](#goal)
	- [Satisfaction](#satisfaction)
	- [Pre-conditions](#pre-conditions)
	- [Basic Flow](#basic-flow)
	- [Sub Flows](#sub-flows)
	- [Post-conditions](#post-conditions)
	- [Exceptions](#exceptions)

## Goal

The system sends error logs to a Sentinel.

## Satisfaction

- [x] This satisfies the requirement of being able to send error logs.

## Pre-conditions

- The Node recieves a request for error logs.

## Basic Flow

1. The Node reads all error logs in local database.
2. The Node responds to the requst with list of all errors.

## Sub Flows

**N/A**

## Post-conditions

- A responce containing errors has been sent to the sentinel.

## Exceptions

**N/A**