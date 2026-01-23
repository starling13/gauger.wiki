# Getting started

## [Making simplest gauge](making_simplest_gauge)

In this example, we'll create a basic round gauge with a linear scale ranging from 0 to 10 units.

### Empty gauge

With no configuration, the gauge appears as an empty round dial.

#### Result

<img width="256" height="256" alt="01_01" src="https://github.com/user-attachments/assets/3e373003-edca-47f5-b356-feb4fc5afeff" />

## Making simple analog clock
 
Our goal is to design a classic 12-hour analog clock face:

[<img width="256" height="256" alt="clock" src="https://github.com/user-attachments/assets/86109dcc-231b-4b2a-a551-257ec52d587e" />](https://github.com/user-attachments/assets/cc775725-a296-4b66-97cc-f66fd7e59cea)

### Basic Configuration 

We'll use the features we've already learned to build the draft clock's scale. 

#### Result

<img width="256" height="256" alt="02_01" src="https://github.com/user-attachments/assets/58dfd00f-dd57-4a68-a135-0f8125ff26c5" />

Not exactly what we have to do...

#### Python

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

#### Yaml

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

### Adjusting Tick Lengths 

The Ticks object has a length property. All dimensions use a normalized coordinate system where the gauge's drawing area sizes span from -1 to 1. 

#### Result

<img width="256" height="256" alt="02_02" src="https://github.com/user-attachments/assets/d70ba60a-2ae5-48c7-9ffb-fbbbe644ae71" />

#### Python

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

#### YAML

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

### Setting Scale Span and Rotation 

The scale object has two important properties: 

* span: the angular width of the scale (in radians for Python, degrees for YAML).
* rotation: the clockwise rotation of the entire scale.

> Note: The Python API uses radians; the YAML format uses degrees for convenience, since angle arithmetic isn't supported in YAML.

#### Result

<img width="256" height="256" alt="02_03" src="https://github.com/user-attachments/assets/5c04f3b8-d84e-4ef1-aea4-b21bf83d428c" />

#### Python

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

#### YAML

```yaml
gauge:
  scales:
    scale1:
      rotation: -90.0
      span: 360.0
...
```

<details>
  <summary>Full code</summary>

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

</details>

### Setting scale radius and ticks labels range

In the above image there is an issue, that '0' mark overlaps with '12'.
Scale object also has properties controlling the radius of the whole scale and range of the values, which major tick labels span.

#### Result

<img width="256" height="256" alt="02_04" src="https://github.com/user-attachments/assets/cb1e9b5c-0c8c-4846-8a37-c8f90f7f371e" />

#### Python

``` python3
...
# Scale has a radius of 0.9 of image half
s.radius = 0.9
...
# Major ticks span range from 1 to 12, excluding 0 which has 12 mark as scale spans whole 360 deg. circle.
s.maj_ticks.label_range = (1.0, 12.0)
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
# Scale has a radius of 0.9 of image half
s.radius = 0.9
# Scale span is 360 deg - full circle
s.span = math.pi * 2.0
# Setting the range of the clock [1; 12] hours, real numbers used.
s.set_range(min_val=0.0, max_val=12.0)
# Major tick and digit label on every hour
s.maj_ticks.count = 12
# Major ticks length is ~ 0.1 of the gauge radius
s.maj_ticks.length = 0.1
# Major ticks span range from 1 to 12, excluding 0 which has 12 mark as scale spans whole 360 deg. circle.
s.maj_ticks.label_range = (1.0, 12.0)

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

#### YAML

``` yaml
gauge:
  scales:
    scale1:
      radius: 0.9
...
      maj_ticks:
        label_range: [1.0, 12.0]
...
```

<details>
  <summary>Full code</summary>

``` yaml
gauge:
  scales:
    scale1:
      range: [0.0, 12.0]
      rotation: -90.0
      span: 360.0
      radius: 0.9
      maj_ticks:
        count: 12
        length: 0.1
        label_range: [1.0, 12.0]
      min_ticks:
        ticks1:
          count: 4
          length: 0.05
```

</details>

### Setting labels and font parameters

#### Result

<img width="256" height="256" alt="clock_thumb" src="https://github.com/user-attachments/assets/717a5569-c03e-47c3-a1ba-b82f6e3cab85" />

#### Python

``` python3
...
# Set precision of the hour digit labels: minimum 1 symbol, not longer then 2
s.maj_ticks.label_prec = (1, 2)
# Relative size of the hour labels font
s.maj_ticks.label_font.size = 0.15
# Face of the hour labels font
s.maj_ticks.label_font.face = gauge.FontFace.SANS
# Common label of the scale
s.label.text = "Toy clock"
# Common label position
s.label.position = (-0.25, -0.5)
# Font face for common label
s.label.font.face = gauge.FontFace.SERIF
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
# Scale has a radius of 0.9 of image half
s.radius = 0.9
# Scale span is 360 deg - full circle
s.span = math.pi * 2.0
# Setting the range of the clock [1; 12] hours, real numbers used.
s.set_range(min_val=0.0, max_val=12.0)
# Major tick and digit label on every hour
s.maj_ticks.count = 12
# Major ticks length is ~ 0.1 of the gauge radius
s.maj_ticks.length = 0.1
# Major ticks span range from 1 to 12, excluding 0 which has 12 mark as scale spans whole 360 deg. circle.
s.maj_ticks.label_range = (1.0, 12.0)
# Set precision of the hour digit labels: minimum 1 symbol, not longer then 2
s.maj_ticks.label_prec = (1, 2)
# Relative size of the hour labels font
s.maj_ticks.label_font.size = 0.15
# Face of the hour labels font
s.maj_ticks.label_font.face = gauge.FontFace.SANS
# Common label of the scale
s.label.text = "Toy clock"
# Common label position
s.label.position = (-0.25, -0.5)
# Font face for common label
s.label.font.face = gauge.FontFace.SERIF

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

#### yaml

``` yaml
gauge:
  scales:
    scale1:
      maj_ticks:
        label_prec: [1, 2]
        label_font:
          face: sans
          size: 0.15
...
      label:
        text: "Toy clock"
        position: [-0.25, -0.5]
        font:
          face: serif
...
```

<details>
  <summary>Full code</summary>

``` yaml
gauge:
  scales:
    scale1:
      range: [0.0, 12.0]
      rotation: -90.0
      span: 360.0
      radius: 0.9
      maj_ticks:
        count: 12
        length: 0.1
        label_range: [1.0, 12.0]
        label_prec: [1, 2]
        label_font:
          face: sans
          size: 0.15
      min_ticks:
        ticks1:
          count: 4
          length: 0.05
      label:
        text: "Toy clock"
        position: [-0.25, -0.5]
        font:
          face: serif
```

</details>

## Making more complex analog clock

In this example more fancy analog clock with 24-hour scale and additional small seconds scale will be made.

### Result
[<img width="256" height="256" alt="complex_clock" src="https://github.com/user-attachments/assets/bcd5b4bd-35b7-490b-b73a-a1ab71507b38" />](https://github.com/user-attachments/assets/d741b71f-00c8-47f5-87ac-828dca01b2ad)