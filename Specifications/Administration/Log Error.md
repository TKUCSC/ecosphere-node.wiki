# Log Error

- [Log Error](#log-error)
	- [Goal](#goal)
	- [Satisfaction](#satisfaction)
	- [Pre-conditions](#pre-conditions)
	- [Basic Flow](#basic-flow)
	- [Sub Flows](#sub-flows)
	- [Post-conditions](#post-conditions)
	- [Exceptions](#exceptions)

## Goal

The system logs system errors to a local database.

## Satisfaction

- [x] This satisfies the requirement of a node being able to log sensor errors.
- [x] This satisfies the requirement of a node being able to log network errors.

## Pre-conditions

- The system failed to read sensor data or send a network request.

## Basic Flow

1. The Node record the time, date and erro type.
2. The log is stored into a local database.

## Sub Flows

**N/A**

## Post-conditions

- An error w/ a time, date and type is logged into the local database.

## Exceptions

**N/A**