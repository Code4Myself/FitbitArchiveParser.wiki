## Summary 
- Sleep data by fitbit
- File name starts with `sleep-****.json`
- File format: `JSON`

## Data Specification(Presumption)

```
[{
  "logId" : 10404382903,
  "dateOfSleep" : "2015-12-25",
  "startTime" : "2015-12-25T18:19:10.000",
  "endTime" : "2015-12-25T18:54:12.000",
  "duration" : 2100000,
  "minutesToFallAsleep" : 16,
  "minutesAsleep" : 19,
  "minutesAwake" : 0,
  "minutesAfterWakeup" : 0,
  "timeInBed" : 35,
  "efficiency" : 100,
  "type" : "classic",
  "infoCode" : 0,
  "levels" : {
    "summary" : {
      "restless" : {
        "count" : 1,
        "minutes" : 16
      },
      "awake" : {
        "count" : 0,
        "minutes" : 0
      },
      "asleep" : {
        "count" : 0,
        "minutes" : 19
      }
    },
    "data" : [{
      "dateTime" : "2015-12-25T18:19:10.000",
      "level" : "restless",
      "seconds" : 960
    },{
      "dateTime" : "2015-12-25T18:35:10.000",
      "level" : "asleep",
      "seconds" : 1140
    }]
  }
}]
```

- **logId** : Unique ID for log data
- **dateOfSleep** : date of Sleep data. format (yyyy-MM-dd)
- **startTime** : start time of sleep. format (yyyy-MM-dd'T'HH:mm:ss.SSS)
- **endTime** : end time of sleep. format (yyyy-MM-dd'T'HH:mm:ss.SSS)
- **duration** : time duration(msec) of approximate sleep time (same as `timeInBed` ?)
- **minutesToFallAsleep** : time duration(min) to fall asleep
- **minutesAsleep** : time duration(min) of asleep
- **minutesAwake** : time duration(min) of awake
- **minutesAfterWakeup** : time duration(min) of waking up
- **timeInBed** : time duration(min) in bed
- **efficiency** : ???
- **type** : ??? (classic/...)
- **infoCode** : ???
- **levels** : detailed data of sleep
  - **summary** : sleep summary of each level(restless/awake/asleep)
    - **count** : the number of indicated sleep level
    - **minutes** : time duration of indicated sleep level
  - **data** : detailed data of sleeps
    - **dateTime** : start time(?) of indicated sleep level
    - **level** : level of sleep (restless/awake/asleep) 
    - **seconds** : time duration(sec) of indicated sleep level
