# Heart Rate data

## Summary 
- File name starts with `heart_rate-****.json`
- File format: `JSON`

## Data Specification(Presumption)
- example  
```
[{
  "dateTime" : "02/07/19 15:00:36",
  "value" : {
    "bpm" : 70,
    "confidence" : 0
  }
},{
  "dateTime" : "02/07/19 15:01:12",
  "value" : {
    "bpm" : 70,
    "confidence" : 0
  }
}]
```

- attributes
  - **dateTime** : time stamp. format (MM/dd/YY HH:mm:ss)
  - **value** : object with BPM value
    - **bpm** : heart rate value in BPM
    - **confidence** : confidentiality of heart beat value
