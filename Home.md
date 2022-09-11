Welcome to the oh-my-posh wiki!
```
"template": " \uf64f {{ .CurrentDate | date .Format }} ",
"template": "\uf64f {{ .CurrentDate | date .Format }} {{ dateInZone \"15:04Z\" .CurrentDate \"UTC\" }}",
"template": " \uf64f {{ dateInZone .Format .CurrentDate \"CST\" }} ",
"template": " \uf64f {{ dateInZone .Format .CurrentDate \"Asia/Shanghai\" }} ",
```

时间设置是机器的时区（America/Los_Angeles），显示的是UTC时间