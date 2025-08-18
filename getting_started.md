# Getting started

## Making simple gauge

In this example the simple round gauge will be made. It has a linear scale from 0 to 10 units.

### Empty gauge

Without any configuration parameters we'll see an empty round gauge.

#### Result

<img width="256" height="256" alt="01_01" src="https://github.com/user-attachments/assets/3e373003-edca-47f5-b356-feb4fc5afeff" />

#### python

Usage of this library comes down to instantiating the **gauge.round_gauge.Object** and **gauge.exporter.Object** classes,
configure gauge object and export it into file.
It has a sense if you should generate gauge in runtime, as part of another library or application. Otherwise use yaml description and exdporting script to generate gauge image.

``` python3
import gauge.exporter
import gauge.round_gauge

gauge1 = gauge.round_gauge.Object()

exporter = gauge.exporter.Object()
exporter.export(gauge1, "/tmp/gauge1.svg")
```

#### yaml

``` yaml
gauge: null
```

### Add scale

To see any fancy dashes and numbers you should add the scales to your gauge.

#### Result

<img width="256" height="256" alt="01_02" src="https://github.com/user-attachments/assets/0c51eede-9980-4546-8223-aeeb318b848c" />

#### python

Import **gauge.scale** module, instantiate scale object and add it to gauge object:

``` python3
import gauge.scale
...
scale1 = gauge.scale.Object()
gauge1.add_scale(scale1)
...
```

<details>
  <summary>Full code</summary>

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

</details>

#### yaml

``` yaml
gauge:
  scales:
    scale1: null
```

### Customizing basic scale parameters

The very basic scale parameters are the range (distance from start to end of a scale in specific units) and number of major scale ticks, by default having number labels.

#### Result

<img width="256" height="256" alt="01_03" src="https://github.com/user-attachments/assets/c6468bf9-2c9d-4407-89d4-b4645991e527" />

#### python

Instantiate the Ticks object for minor ticks. The ticks count means number of the minor ticks between 2 major ones.

``` python3
...
scale1.set_range(0.0, 10.0)
scale1.maj_ticks.count = 9
...
```

<details>
  <summary>Full code</summary>

``` python3
import gauge.exporter
import gauge.round_gauge
import gauge.scale

gauge1 = gauge.round_gauge.Object()

scale1 = gauge.scale.Object()
gauge1.add_scale(scale_object=scale1)
scale1.set_range(min_val=0.0, max_val=10.0)
scale1.maj_ticks.count = 10

exporter = gauge.exporter.Object()
exporter.export(obj=gauge1, file_path="/tmp/gauge1.svg")
```

</details>

#### yaml

``` yaml
gauge:
  scales:
    scale1:
      range: [0.0, 10.0]
      maj_ticks:
        count: 10
```

### Add minor ticks

#### Result

<img width="256" height="256" alt="01_04" src="https://github.com/user-attachments/assets/53eea330-773e-444d-bcb1-9a811ae30b48" />


#### python


``` python3
...
scale1.set_range(0.0, 10.0)
scale1.maj_ticks.count = 9
...
```

<details>
  <summary>Full code</summary>

``` python3
import gauge.exporter
import gauge.round_gauge
import gauge.scale

gauge1 = gauge.round_gauge.Object()

scale1 = gauge.scale.Object()
gauge1.add_scale(scale_object=scale1)
scale1.set_range(min_val=0.0, max_val=10.0)
scale1.maj_ticks.count = 10

mt1 = gauge.Ticks()
scale1.add_minor_ticks(ticks=mt1)
mt1.count = 10

exporter = gauge.exporter.Object()
exporter.export(obj=gauge1, file_path="/tmp/gauge1.svg")
```

</details>


#### yaml

``` yaml
gauge:
  scales:
    scale1:
      range: [0.0, 10.0]
      maj_ticks:
        count: 10
      min_ticks:
        ticks1:
          count: 1
```