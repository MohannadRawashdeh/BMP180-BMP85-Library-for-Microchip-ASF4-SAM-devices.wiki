Welcome to the BMP180-BMP85-Library-for-Microchip-ASF4-SAM-devices wiki!

This Library has been created thanks to Bosch official library for BMP180 sensor.

I only added I2C driver to library to make it supported with SAM Devices from Microchip that using ASF4 and Atmel start.

All the library files must be included in you project inside a folder called (bmp180) and you will find 3 files

**1. bmp180.h**

**2. bmp180.c**

**3. bmp180_support.c**

functions you will need to use:

> bmp180_read_temperature();

this function will return the temperature reading from the sensor in Celsius.

> bmp180_read_pressure();

read the atmosphere pressure from the sensor and return the value as uint32_t , the value in Pascale(pa).

> bmp180_read_SeaLevelPressure(u32 realAltitude);

this function will return the sea Level pressure on the given altitude (in meter), real altitude will be your locations' elevation from sea level ([check here](https://www.freemaptools.com/elevation-finder.htm))

> bmp180_get_AltitudeFromPressure(SeaLevelPressure,pressure);

you can get the altitude of your current location using this function (in meter)

sea level presure in default is 101325 pa and you can change it depend on your location from bmp.h line #752

> #define SeaLevelPressure  101325


![Serial port output](https://1.bp.blogspot.com/-IJpjsPolEGU/XoSxPDhQhtI/AAAAAAAADMU/QxmfbrE97u024n5DjkmmU1RgWpCVnGhSgCLcBGAsYHQ/s1600/Serial%2Bport%2Bout.png)