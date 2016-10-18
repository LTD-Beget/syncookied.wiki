syncookied supports sending metrics to [influxdb](https://www.influxdata.com/) over udp.
You can use [grafana](http://grafana.org/) for visualization.

![grafana dashboard](https://camo.githubusercontent.com/fc32a669531cd8b94e4a126017a86bc2588468d7/687474703a2f2f692e696d6775722e636f6d2f59354868516d682e706e67)

###  Configuring influxdb
Add this section to influxdb.conf:

```
[[udp]]
  enabled = true
  bind-address = ":8089"
  database = "syncookied"
  retention-policy = ""
  batch-size = 5000
  batch-pending = 10
  read-buffer = 0
  batch-timeout = "1s"
  precision = ""
```

### Configuring grafana
Add influxdb as a data source


### Metrics
`rx_pps` - packets received per second
`tx_pps` - packets sent per second
...