### Import

<code> >> import cobwebiot.beagle as bbb </code>

### Accelerometer
#### Load

<code> >> acc = bbb.ACC() </code>

#### Read x,y

<code> >> g = acc.read() \n # g[0] is x, g[1] is y, and g[2] is x </code>

### Analog to Digital Convertor
#### Load

<code> >> adc = bbb.ADC() </code>

#### Start

<code> >> adc.start() </code>

#### Read

<code> >> v = adc.read() # Voltage reading from ADC </code>

### Build-in function

<code> >> bbb.blink("P8_10",3)  # Blink at P8_10 for 3 second interval</code>