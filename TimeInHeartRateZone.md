## Summary 
- time in heart rate zone data by fitbit
- File name starts with `time_in_heart_rate_zones-****.json`
- File format: `JSON`

## Data Specification(Presumption)

```
[{
  "dateTime" : "08/29/19 00:00:00",
  "value" : {
    "valuesInZones" : {
      "IN_DEFAULT_ZONE_1" : 66.0,
      "BELOW_DEFAULT_ZONE_1" : 427.0,
      "IN_DEFAULT_ZONE_2" : 1.0,
      "IN_DEFAULT_ZONE_3" : 0.0
    }
  }
}]
```

- **dateTime** (string) : time stamp. format (MM/dd/YY HH:mm:ss).
- **value** (object) : 
  - **valueInZones** (object) : 
    - **IN_DEFAULT_ZONE_1** (double) : ???
    - **BELOW_DEFAULT_ZONE_1** (double) : ???
    - **IN_DEFAULT_ZONE_2** (double) : ???
    - **IN_DEFAULT_ZONE_3** (double) : ???