# Welcome to the API Description Page
Current testing domain page: https://kazebusmap.herokuapp.com/routes
## 1. Route List
**Request**: /routes  
**Method**: GET  
**Response**:  
``` json
{  
  "routes": [  
		{  
			"route_id": 39,  
			"color": "ff0000"  
		},  
		{  
			"route_id": 51,  
			"color": "0000ff"  
		},  
	        ....  
	]  
}  
```
## 2. Route Info
**Request**: /route/{route_id}  
**Examples**: /39  
**METHOD**: GET  
**Response**:
```json
{
	"route_id": 39,
	"route_type": 2
}
```
### 3. Station list
**Request**: /stops/{route_id}-{direction_id}  
**Example**: /68-0, /68-1  
**Response**:
```json
{
	"stops": [
		{
			"stop_id": 1,
			"stop_name": "hikari",
			"location": {
				"lat": 11.058186,
				"lon": 106.683732
			}
		},
		{
			"stop_id": 1,
			"stop_name": "hikari",
			"location": {
				"lat": 11.058186,
				"lon": 106.683732
			}
		},
		{
			"stop_id": 1,
			"stop_name": "hikari",
			"location": {
				"lat": 11.058186,
				"lon": 106.683732
			}
		},
                 .....
	]
}
```

## 4. StopTime
**Request**: /stoptime/{routes_id}-{direction}-{stop_id}  
**Example**: /stoptime/68-0-1  
**Response**:
```json
{
	"stop_times": [
		{
			"trip_id": 20,
			"stop_name": "hikari",
			"time": "08:30",
			"off_dates": "T7,CN"
		},
		{
			"trip_id": 21,
			"stop_name": "hikari",
			"time": "09:30",
			"off_dates": "none"
		},
                ....
	]
}
```

## 5.Trip
**Request**: /trip/{route_id}-{direction_id}  
**Example**: /trip/68-0  
**Response**:
```json
{
	"trips": [
		{
			"trip_id": 21,
			"stops": [
				{
					"stop_id": 1,
					"stop_name": "hikari",
					"location": {
						"lat": 11.058186,
						"lon": 106.683732
					},
					"time": "08:30"
				},
				{
					"stop_id": 97,
					"stop_name": "MIDORI PARK",
					"location": {
						"lat": 11.068816,
						"lon": 106.677436
					},
					"time": "08:33"
				},
                                ....
	]
}
```