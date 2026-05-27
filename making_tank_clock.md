# Making more complex analog clock

In this tutorial, we'll build a sophisticated analog clock featuring a 24-hour display with an integrated seconds sub-dial.

## Result
[<img width="256" height="256" alt="complex_clock" src="https://github.com/user-attachments/assets/bcd5b4bd-35b7-490b-b73a-a1ab71507b38" />](https://github.com/user-attachments/assets/d741b71f-00c8-47f5-87ac-828dca01b2ad)

## Basic scale

Building on concepts from the [previous example](making_simple_analog_clock), we can create the foundation for our clock. However, we'll need additional refinements to achieve the desired appearance.

It's worth to say, that the scale object can have more than 1 minor ticks objects. In this example one minor ticks object represents minutes marks, where the second one represents the odd hour marks, which has no digit labels and not represented by major ticks object.

### Result

<img width="256" height="256" alt="03_01" src="https://github.com/user-attachments/assets/44058be0-93f9-4361-b1b3-802aacc25784" />

### Python

``` python3
# Main object for gauge
o = gauge.round_gauge.Object()

# Main 24-hour scale of the clock
s = gauge.scale.Object()
# Add scale object to gauge before any other actions
# because it changes some properties of the scale
o.add_scale(scale_object=s)
# Rotate 90 deg CCW to orient 12 hour tick up
s.rotation = -math.pi / 2.0
# Scale has a radius of 0.95 of image half
s.radius = 0.95
# Scale span is 360 deg - full circle
s.span = math.pi * 2.0
# Setting the range of the clock [1; 24] hours, (real numbers used!).
s.set_range(min_val=0.0, max_val=24.0)
# Major tick and digit label on every 2 hours (even hours)
s.maj_ticks.count = 12
# Major ticks length is ~ 0.1 of the gauge radius
s.maj_ticks.length = 0.1
# Major ticks span range from 1 to 24, excluding 0 which has 24 mark as scale spans whole 360 deg. circle.
s.maj_ticks.label_range = (1.0, 24.0)
# Set precision of the hour digit labels: minimum 1 symbol, not longer then 2
s.maj_ticks.label_prec = (1, 2)
# Relative size of the hour labels font
s.maj_ticks.label_font.size = 0.11
# Face of the hour labels font
s.maj_ticks.label_font.face = gauge.FontFace.SANS

# Common label of the scale
s.label.text = "Tank clock"
# Common label position
s.label.position = (-0.3, 0.4)
# Font face for common label
s.label.font.face = gauge.FontFace.MONO

# Minor ticks object for odd hours
mt = gauge.Ticks()
# First of all add it to the scale
s.add_minor_ticks(ticks=mt)
# 1 ticks between 2 hours for odd hours
mt.count = 1
# Minor ticks are shorter then major
mt.length = 0.06

# Minor ticks for main scale minutes:
mt = gauge.Ticks()
s.add_minor_ticks(ticks=mt)
# 4 ticks forms 5 intervals for minutes between hour ticks
mt.count = 4
# Shorter then odd hours ticks
mt.length = 0.04

e.export(o, "/tmp/tank_clock.svg")
```

## Further adjustments of the scale labels

Now we'll set the radius of the labels virtual circle (setting the distanse from labels to tick markers) and add minor ticks labels.

### Result

<img width="256" height="256" alt="03_02" src="https://github.com/user-attachments/assets/2975f7bb-e283-4b43-a0d8-c488ad50e3de" />

### Python

``` python3
...
# Face of the hour labels font
s.maj_ticks.label_font.face = gauge.FontFace.SANS
# Set radius of the virtual circle along which labels are placed
s.label_radius = 0.75
...
# Minor ticks are shorter then major
mt.length = 0.06

# Draw labels on minor ticks
mt.draw_labels = True
# Font size of the minor ticks is slighter smaller the in major ones
mt.label_font.size = 0.075
# Minor ticks span range from 0 to 24, so to add mark on 1 hour
mt.label_range = (0.0, 24.0)
# Set precision of the hour digit labels: minimum 1 symbol, not longer then 2
mt.label_prec = (1, 2)
...
```

<details>
  <summary>Full code</summary>

``` python3
# Main object for gauge
o = gauge.round_gauge.Object()

# Main 24-hour scale of the clock
s = gauge.scale.Object()
# Add scale object to gauge before any other actions
# because it changes some properties of the scale
o.add_scale(scale_object=s)
# Rotate 90 deg CCW to orient 12 hour tick up
s.rotation = -math.pi / 2.0
# Scale has a radius of 0.95 of image half
s.radius = 0.95
# Scale span is 360 deg - full circle
s.span = math.pi * 2.0
# Setting the range of the clock [1; 24] hours, (real numbers used!).
s.set_range(min_val=0.0, max_val=24.0)
# Major tick and digit label on every 2 hours
s.maj_ticks.count = 12
# Major ticks length is ~ 0.1 of the gauge radius
s.maj_ticks.length = 0.1
# Major ticks span range from 1 to 24, excluding 0 which has 24 mark as scale spans whole 360 deg. circle.
s.maj_ticks.label_range = (1.0, 24.0)
# Set precision of the hour digit labels: minimum 1 symbol, not longer then 2
s.maj_ticks.label_prec = (1, 2)
# Relative size of the hour labels font
s.maj_ticks.label_font.set_size(0.11)
# Face of the hour labels font
s.maj_ticks.label_font.set_face(gauge.FontFace.SANS)
# Set radius of the virtual circle along which labels are placed
s.label_radius = 0.75

# Common label of the scale
s.label.text = "Tank clock"
# Common label position
s.label.position = (-0.3, 0.4)
# Font face for common label
s.label.font.set_face(gauge.FontFace.MONO)

# Minor ticks object
mt = gauge.Ticks()
# First of all add it to the scale
s.add_minor_ticks(ticks=mt)
# 1 ticks between 2 hours for odd hours
mt.count = 1
# Minor ticks are shorter then major
mt.length = 0.06
# Draw labels on minor ticks
mt.draw_labels = True
# Font size of the minor ticks is slighter smaller the in major ones
mt.label_font.set_size(0.075)
# Minor ticks span range from 0 to 24, so to add mark on 1 hour
mt.label_range = (0.0, 24.0)
# Set precision of the hour digit labels: minimum 1 symbol, not longer then 2
mt.label_prec = (1, 2)

# Minor ticks for main scale minutes:
mt = gauge.Ticks()
s.add_minor_ticks(ticks=mt)
# 4 ticks forms 5 intervals for minutes between hour ticks
mt.count = 4
# Shorter then odd hours ticks
mt.length = 0.04

e.export(o, "/tmp/tank_clock.svg")
```
</details>

## Add small scale for stop-watch or timer

This scale has nothing we don't see before, but it has much smaller radius then main scale is and is shifted downwards.

### Result

<img width="256" height="256" alt="complex_clock" src="https://github.com/user-attachments/assets/bcd5b4bd-35b7-490b-b73a-a1ab71507b38" />

### Python

``` python
...
# Shorter then odd hours ticks
mt.length = 0.04

# Additional scale for stopwatch/timer
s = gauge.scale.Object()
o.add_scale(s)
s.rotation = -math.pi / 2.0
# Auxilliary scale is shifted to the bottom
s.position = (0, -0.3)
# It's much smaller then main scale
s.radius = 0.33
s.span = math.pi * 2.0
# Whole circle is 60 min/sec
s.set_range(0.0, 60.0)
# A dozen of 5-min/sec ticks
s.maj_ticks.count = 12
s.maj_ticks.label_prec = (1, 2)
s.maj_ticks.label_range = (0.0, 55.0)

# Ticks for single minutes/seconds
mt = gauge.Ticks()
s.add_minor_ticks(ticks=mt)
mt.count = 4
mt.length = 0.02
mt.range = (0.0, 60.0)
s.maj_ticks.count = 12
s.maj_ticks.length = 0.04
s.maj_ticks.label_font.set_size(0.06)
s.label_radius = 0.23

e.export(o, "/tmp/tank_clock.svg")
```

<details>
  <summary>Full code</summary>

``` python3
# Main object for gauge
o = gauge.round_gauge.Object()

# Main 24-hour scale of the clock
s = gauge.scale.Object()
# Add scale object to gauge before any other actions
# because it changes some properties of the scale
o.add_scale(scale_object=s)
# Rotate 90 deg CCW to orient 12 hour tick up
s.rotation = -math.pi / 2.0
# Scale has a radius of 0.95 of image half
s.radius = 0.95
# Scale span is 360 deg - full circle
s.span = math.pi * 2.0
# Setting the range of the clock [1; 24] hours, (real numbers used!).
s.set_range(min_val=0.0, max_val=24.0)
# Major tick and digit label on every 2 hours
s.maj_ticks.count = 12
# Major ticks length is ~ 0.1 of the gauge radius
s.maj_ticks.length = 0.1
# Major ticks span range from 1 to 24, excluding 0 which has 24 mark as scale spans whole 360 deg. circle.
s.maj_ticks.label_range = (1.0, 24.0)
# Set precision of the hour digit labels: minimum 1 symbol, not longer then 2
s.maj_ticks.label_prec = (1, 2)
# Relative size of the hour labels font
s.maj_ticks.label_font.set_size(0.11)
# Face of the hour labels font
s.maj_ticks.label_font.set_face(gauge.FontFace.SANS)
# Set radius of the virtual circle along which labels are placed
s.label_radius = 0.75

# Common label of the scale
s.label.text = "Tank clock"
# Common label position
s.label.position = (-0.3, 0.4)
# Font face for common label
s.label.font.set_face(gauge.FontFace.MONO)

# Minor ticks object
mt = gauge.Ticks()
# First of all add it to the scale
s.add_minor_ticks(ticks=mt)
# 1 ticks between 2 hours for odd hours
mt.count = 1
# Minor ticks are shorter then major
mt.length = 0.06
# Draw labels on minor ticks
mt.draw_labels = True
# Font size of the minor ticks is slighter smaller the in major ones
mt.label_font.set_size(0.075)
# Minor ticks span range from 0 to 24, so to add mark on 1 hour
mt.label_range = (0.0, 24.0)
# Set precision of the hour digit labels: minimum 1 symbol, not longer then 2
mt.label_prec = (1, 2)

# Minor ticks for main scale minutes:
mt = gauge.Ticks()
s.add_minor_ticks(ticks=mt)
# 4 ticks forms 5 intervals for minutes between hour ticks
mt.count = 4
# Shorter then odd hours ticks
mt.length = 0.04

# Additional scale for stopwatch/timer
s = gauge.scale.Object()
o.add_scale(s)
s.rotation = -math.pi / 2.0
# Auxilliary scale is shifted to the bottom
s.position = (0, -0.3)
# It's much smaller then main scale
s.radius = 0.33
s.span = math.pi * 2.0
# Whole circle is 60 min/sec
s.set_range(0.0, 60.0)
# A dozen of 5-min/sec ticks
s.maj_ticks.count = 12
s.maj_ticks.label_prec = (1, 2)
s.maj_ticks.label_range = (0.0, 55.0)

# Ticks for single minutes/seconds
mt = gauge.Ticks()
s.add_minor_ticks(ticks=mt)
mt.count = 4
mt.length = 0.02
mt.range = (0.0, 60.0)
s.maj_ticks.count = 12
s.maj_ticks.length = 0.04
s.maj_ticks.label_font.set_size(0.06)
s.label_radius = 0.23

e.export(o, "/tmp/tank_clock.svg")
```
</details>
