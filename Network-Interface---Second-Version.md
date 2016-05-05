# Requirements

## Server

### register
Parameters: 
```
{}
```
(None)

Return: 
```
{
   'success': int,
   'id': string(16)
}
```

### sendUpdate
Parameters:
```
{
  'id': string(16),
  'points': list(areaID: int, points: long)
}
```
Return:
```
{
   'success': int
}
```

### getHighscore
Parameters:
```
{}
```
(None)

Return:
```
{
'highscore': list(areaID: int, points_best_3: long[3], position: int)
}
```
