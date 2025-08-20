# Getting started

## Making simplest gauge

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

# Making simple analog clock

What we intended to do is:

[<img width="256" height="256" alt="clock" src="https://github.com/user-attachments/assets/86109dcc-231b-4b2a-a551-257ec52d587e" />](https://github.com/user-attachments/assets/cc775725-a296-4b66-97cc-f66fd7e59cea)

## Basic options

Let's start with all the known features of the gauge_maker to form a classic 12-hour analog clock scale.

### Result

<img width="256" height="256" alt="02_01" src="https://github.com/user-attachments/assets/58dfd00f-dd57-4a68-a135-0f8125ff26c5" />

Not exactly what we have to do...

### Python

``` python3
import gauge.exporter
import gauge.round_gauge
import gauge.scale

# Main object for gauge
o = gauge.round_gauge.Object()

# First and the only scale of the classic clock
s = gauge.scale.Object()
# Add scale object to gauge before any other actions
# because it changes some properties of the scale
o.add_scale(scale_object=s)
# Setting the range of the clock [1; 12] hours, real numbers used.
s.set_range(min_val=0.0, max_val=12.0)
# Major tick and digit label on every hour
s.maj_ticks.count = 12

# Minor ticks object
mt = gauge.Ticks()
# First of all add it to the scale
s.add_minor_ticks(ticks=mt)
# 4 ticks between hours on every minute
mt.count = 4

# SVG-exporter object
e = gauge.exporter.Object()
# Export the shining new gauge to file
e.export(obj=o, file_path="/tmp/clock.svg")
```

### Yaml

``` yaml
gauge:
  scales:
    scale1:
      range: [0.0, 12.0]
      maj_ticks:
        count: 12
      min_ticks:
        ticks1:
          count: 4
```

## Setting ticks length, 

Tick object has a property "length". All sizes uses coordinate system, where gauge image area has coordinates [-1; 1].

### Result

<img width="256" height="256" alt="02_02" src="https://github.com/user-attachments/assets/d70ba60a-2ae5-48c7-9ffb-fbbbe644ae71" />

### Python

``` python3
...
s.maj_ticks.length = 0.1
...
mt.length = 0.05
...
```

<details>
  <summary>Full code</summary>

``` python3
import gauge.exporter
import gauge.round_gauge
import gauge.scale

# Main object for gauge
o = gauge.round_gauge.Object()

# First and the only scale of the classic clock
s = gauge.scale.Object()
# Add scale object to gauge before any other actions
# because it changes some properties of the scale
o.add_scale(scale_object=s)
# Setting the range of the clock [1; 12] hours, real numbers used.
s.set_range(min_val=0.0, max_val=12.0)
# Major tick and digit label on every hour
s.maj_ticks.count = 12
# Major ticks length is ~ 0.1 of the gauge radius
s.maj_ticks.length = 0.1

# Minor ticks object
mt = gauge.Ticks()
# First of all add it to the scale
s.add_minor_ticks(ticks=mt)
# 4 ticks between hours on every minute
mt.count = 4
# Minor ticks are shorter then major
mt.length = 0.05

# SVG-exporter object
e = gauge.exporter.Object()
# Export the shining new gauge to file
e.export(obj=o, file_path="/tmp/clock.svg")
```

</details>

### YAML

``` yaml
gauge:
  scales:
    scale1:
      range: [0.0, 12.0]
      maj_ticks:
        count: 12
        length: 0.1
      min_ticks:
        ticks1:
          count: 4
          length: 0.05
```

## Setting span and rotation of the scale

The **scale** object has a 'span' property, defining the angle of the circle which scale spans and a 'rotation' property, which defines how much the whole scale will be rotated in the CW direction.
For now, these values are real numbers. Python library uses radians to measure the angles, yaml format uses degrees as the computations between degrees and radians are impossible in yaml and trivial in python.

### Result

<img width="256" height="256" alt="02_03" src="https://github.com/user-attachments/assets/5c04f3b8-d84e-4ef1-aea4-b21bf83d428c" />

### Python

``` python3
...
import math
...
s.rotation = math.pi / 2.0
s.span = math.pi * 2.0
...
```

<details>
  <summary>Full code</summary>

``` python3
import gauge.exporter
import gauge.round_gauge
import gauge.scale

# Main object for gauge
o = gauge.round_gauge.Object()

# First and the only scale of the classic clock
s = gauge.scale.Object()
# Add scale object to gauge before any other actions
# because it changes some properties of the scale
o.add_scale(scale_object=s)
# Rotate 90 deg CCW to orient 12 hour tick up
s.rotation = -math.pi / 2.0
# Scale span is 360 deg - full circle
s.span = math.pi * 2.0
# Setting the range of the clock [1; 12] hours, real numbers used.
s.set_range(min_val=0.0, max_val=12.0)
# Major tick and digit label on every hour
s.maj_ticks.count = 12
# Major ticks length is ~ 0.1 of the gauge radius
s.maj_ticks.length = 0.1

# Minor ticks object
mt = gauge.Ticks()
# First of all add it to the scale
s.add_minor_ticks(ticks=mt)
# 4 ticks between hours on every minute
mt.count = 4
# Minor ticks are shorter then major
mt.length = 0.05

# SVG-exporter object
e = gauge.exporter.Object()
# Export the shining new gauge to file
e.export(obj=o, file_path="/tmp/clock.svg")
```

</details>

### YAML

``` yaml
gauge:
  scales:
    scale1:
      range: [0.0, 12.0]
      rotation: -90.0
      span: 360.0
      maj_ticks:
        count: 12
        length: 0.1
      min_ticks:
        ticks1:
          count: 4
          length: 0.05
```
