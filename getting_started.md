# Getting started

## Making simple gauge

In this example the simple round gauge will be made. It has a linear scale from 0 to 10 units.

### Empty gauge

**Result**

<img width="256" height="256" alt="01_01" src="https://github.com/user-attachments/assets/3e373003-edca-47f5-b356-feb4fc5afeff" />

**python**

``` python3
import gauge.exporter
import gauge.round_gauge

gauge1 = gauge.round_gauge.Object()

exporter = gauge.exporter.Object()
exporter.export(gauge1, "/tmp/gauge1.svg")
```

**yaml**

``` yaml
gauge: null
```

### Add scale

**Result**

<img width="256" height="256" alt="01_02" src="https://github.com/user-attachments/assets/0c51eede-9980-4546-8223-aeeb318b848c" />

**python**

``` python3
import gauge.exporter
import gauge.round_gauge
import gauge.scale

gauge1 = gauge.round_gauge.Object()

scale1 = gauge.scale.Object()
gauge1.add_scale(scale1)

exporter = gauge.exporter.Object()
exporter.export(gauge1, "/tmp/gauge1.svg")
```

**yaml**
``` yaml
gauge:
  scales:
    scale1: null
```



