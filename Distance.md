## Summary 
- movement distance data? by fitbit
- File name starts with `distance-****.json`
- File format: `JSON`

## Data Specification(Presumption)

```
[{
  "dateTime" : "06/14/16 23:09:00",
  "value" : "436"
},{
  "dateTime" : "06/14/16 23:10:00",
  "value" : "726"
}]
```

- **dateTime** (string) : time stamp. format (MM/dd/YY HH:mm:ss)
- **value** (int) : movement distance value(meter)?
