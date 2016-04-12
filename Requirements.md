# Requirements

## Server

poweruplist: 
(id, lat, lng, type)

### Messages
| Name          | Parameters    | Return    |
| ------------- | ------------- | --------- |
| register      | none          | string:32 |
| login         | id:string(32) | bool      |
| zebra stripes | are neat      |    $1 |


#### register
Parameters: 
 - lat:float
 - lng:float
Return: 
 {
   'success': int,
   'powerups': list(id:int, lat:float, lng:float, type:int),
   'highscores': list(id:int, list(name:string, points:int) )
 }

#### login
Parameters: 
 - id:string(16)
 - lat:float
 - lng:float
Return: 
 {
   'success': int,
   'powerups': list(id:int, lat:float, lng:float, type:int),
   'highscores': list(id:int, list(name:string, points:int) )
 }

