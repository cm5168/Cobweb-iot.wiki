### Import

<code> >> import cobwebiot.beagle as bbb </code>

### Accelerometer
##### 1. Load

<code> >> acc = bbb.ACC() </code>

##### 2. Read x,y,z

<code> >> g = acc.read() </code>

<code> # g[0] is x, g[1] is y, and g[2] is x </code>

### Analog to Digital Convertor
##### 1. Load

<code> >> adc = bbb.ADC() </code>

##### 2. Start

<code> >> adc.start() </code>

##### 3. Read

<code> >> v = adc.read() # Voltage reading from ADC </code>

### Build-in function

<code> >> bbb.blink("P8_10",3)  # Blink at P8_10 for 3 second interval</code>