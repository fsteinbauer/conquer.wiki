# Requirements

## Server

### register
Parameters: 
 - lat:float
 - lng:float
Return: 
```
{
   'success': int,
   'id': string(16)
   'powerups': list(id:int, lat:float, lng:float, type:int),
   'highscores': list(id:int, list(id:string, name:string, points:int) )
}
```

### login
Parameters: 
 - id:string(16)
 - lat:float
 - lng:float

Return: 
```
{
   success: int,
   powerups: list(id:int, lat:float, lng:float, type:int),
   highscores: list(id:int, list(id:string, name:string, points:int) )
}
```


### usepowerup
Parameters:
 - userid:string(16)
 - lat:float
 - lng:float

Return:
```
{
   success: int,
   type: int
}
```

### update
Parameters:
 - userid:string(16)
 - lat:float
 - lng:float

Return:
```
{
   success: int,
   powerups: list(id:int, lat:float, lng:float, type:int)
}
```

### sendResult
Parameters:
 - userid:string(16)
 - distance: list(area:int, distance:float)

Return:
```
{
   success: int
}
``` 

