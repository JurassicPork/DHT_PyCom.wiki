Welcome to the DHT_PyCom wiki!
![dht11 & dht22](https://cdn-learn.adafruit.com/guides/images/000/000/034/medium800/dhtsensors.jpg)

DHT11 vs DHT22
We have two versions of the DHT sensor, they look a bit similar and have the same pinout, but have different characteristics. Here are the specs:

# DHT11
 *     Ultra low cost
 *     3 to 5V power and I/O
 *     2.5mA max current use during conversion (while requesting data)
 *     Good for 20-80% humidity readings with 5% accuracy
 *     Good for 0-50°C temperature readings ±2°C accuracy
 *     No more than 1 Hz sampling rate (once every second)
 *     Body size 15.5mm x 12mm x 5.5mm
 *     4 pins with 0.1" spacing

# DHT22
 *    Low cost
 *     3 to 5V power and I/O
 *     2.5mA max current use during conversion (while requesting data)
 *     Good for 0-100% humidity readings with 2-5% accuracy
 *     Good for -40 to 125°C temperature readings ±0.5°C accuracy
 *     No more than 0.5 Hz sampling rate (once every 2 seconds)
 *     Body size 15.1mm x 25mm x 7.7mm
 *     4 pins with 0.1" spacing

As you can see, the DHT22 is a little more accurate and good over a slightly larger range. Both use a single digital pin and are 'sluggish' in that you can't query them more than once every second or two.

