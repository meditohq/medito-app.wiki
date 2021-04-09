Here is the new logic for the streak we were thinking of:

We have two text files in the app logging the current streak `CS` and longest streak `LS`.


# Files

## Current streak (`CS`)

### Format
```
Date: {{DD-MM-YYYY HH:MM:SS}}
Streak score: {{current streak}}
```
### Default value
```
Date: 01-01-1970 00:00:00
Streak score: 0
```


## Longest streak (`LS`)
### Format
```
Streak score: {{longest streak}}
```
### Default value
```
Streak score: 0
```

----


# Logic

## Current streak (`CS`)

### After completing a session

#### Streak progression

If `CS date` != `current date` AND `CS time` < 32 hours from `current time` 

then increase `CS score` by `1` and replace `CS date` by `current date`

#### Meditating the same day, so no progression

If `CS date` == `current date` AND `CS time` < 32 hours from `current time` 

then do nothing

#### Meditating after timeframe, so streak goes back to 1

If `CS date` != `current date` AND `CS time` > 32 hours from `current time` 

then replace `CS streak score` by `1` and replace `CS date` by `current date`



### When opening the app

#### Meditating the same day, so no progression

If `CS date` == `current date` AND `CS time` < 32 hours from `current time` 

then do nothing

#### Haven't meditated within timeframe, so no streak

If `CS date` != `current date` AND `CS time` > 32 hours from `current time` 

then replace `CS streak score` by `0` and replace `CS date` by `current date`


## Longest streak (`LS`)

### After completing a session

If `CS streak score` > `LS streak score`

then 

replace `LS streak score` with `CS streak score` 

else

do nothing

