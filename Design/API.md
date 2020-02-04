# API

- [API](#api)
	- [Sensory](#sensory)
		- [Send Data](#send-data)
	- [Administration](#administration)
		- [Send Error](#send-error)

## Sensory

### Send Data

**target:** `$sentinel_url/api/log/data
**payload:**
```json
{
	"time": string:Time,
	"temp": number:int,
	"pressure": number:int,
	"humidity": number:int
}
```
**responce:**
```json
{
	"success": number:boolean,
	"message": string
}
```

## Administration

### Send Error

**target:** `$sentinel_url/api/log/error
**payload:**
```json
[
	{
		"time": string:Time,
		"type": number:int
	},
	...
]
```
**responce:**
```json
{
	"success": number:boolean,
	"message": string
}
```
