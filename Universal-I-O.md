The board have 3 universal I/O. Scheme of this:

![I/O scheme](http://igorkov.org/images/bcomp11v2/bcomp11v2-ios1-an2.png)

You can use it in some scenario:

### Analog input

![Analog input scheme](http://igorkov.org/images/bcomp11v2/bcomp11v2-ios3-ain.png)

Maximum input voltage: Vmax = 3.3V*(R16+R17)/R17. Please calculation R16/R17 for you voltage range.

### Open-drain output

![Open-drain output](http://igorkov.org/images/bcomp11v2/bcomp11v2-ios4-out.png)

### 5V tolerance digital I/O

![5V tolerance digital I/O](http://igorkov.org/images/bcomp11v2/bcomp11v2-ios5-io33.png)

### Termistor connect

AN1 also have addition resistor R8, it avail connect NTC-termistor:

![5V tolerance digital I/O](http://igorkov.org/images/bcomp11v2/bcomp11v2-ios6-termist.png)

The second termistor pin connect to ground.
