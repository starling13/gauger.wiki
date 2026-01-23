## Making simplest gauge

In this example, we'll create a basic round gauge with a linear scale ranging from 0 to 10 units.

### Empty gauge

With no configuration, the gauge appears as an empty round dial.

#### Result

<img width="256" height="256" alt="01_01" src="https://github.com/user-attachments/assets/3e373003-edca-47f5-b356-feb4fc5afeff" />

#### python

Using the library involves instantiating the gauge.round_gauge.Object and gauge.exporter.Object classes, configuring the gauge, and exporting it to a file.
This approach is meaningful when generating gauges dynamically at runtime — such as within another application or library. For static designs, consider using a YAML description with the built-in export script.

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

### Adding a Scale 

To display any fancy tick marks and numerical labels, you need to add a scale to your gauge. 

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

### Customizing Basic Scale Parameters 

Key scale properties include the value range (from minimum to maximum) and the number of major ticks, which are typically labeled with numbers.

#### Result

<img width="256" height="256" alt="01_03" src="https://github.com/user-attachments/assets/c6468bf9-2c9d-4407-89d4-b4645991e527" />

#### python

Instantiate the Ticks object for minor ticks. The ticks count means number of the minor ticks between 2 major ones.

``` python3
...
scale1.set_range(0.0, 10.0)
scale1.maj_ticks.count = 10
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

### Adding Minor Ticks 

Minor ticks appear between major ticks and help improve readability. 

#### Result

<img width="256" height="256" alt="01_04" src="https://github.com/user-attachments/assets/53eea330-773e-444d-bcb1-9a811ae30b48" />


#### python

Create a Ticks object for minor ticks. The 'count' property specifies how many minor ticks appear between two adjacent major ticks.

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
