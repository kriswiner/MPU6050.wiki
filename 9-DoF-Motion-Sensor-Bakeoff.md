Since I wrote about [Affordable 9 DoF Sensor Fusion](https://github.com/kriswiner/MPU-6050/wiki/Affordable-9-DoF-Sensor-Fusion) more than a year ago I have made sufficient progress in my continuing studies of motion sensors and sensor fusion to warrant another article. This time I will compare the performance of several popular pressure sensors and 9-axis (integrated accelerometers, gyroscopes, and magnetometers) motion sensors and how their differences affect simple open-source sensor fusion results.

The pressure sensors are Measurement Specialties' [MS5637](http://www.meas-spec.com/product/pressure/MS5637-02BA03.aspx), ST Microelectronics' [LPS25H](http://www.st.com/web/catalog/sense_power/FM89/SC1316/PF255230?icmp=pf255230_pron_pr_feb2014), Bosch's [BMP280](http://www.bosch-sensortec.com/en/homepage/products_3/environmental_sensors_1/bmp280/bmp280), and Invensense's [ICS20732](http://www.invensense.com/products/7-axis/) new 7-axis (accel/gyro/pressure sensor) motion sensor.

![Pressure Sensor Test Board](https://cloud.githubusercontent.com/assets/6698410/7903296/0e2c87fa-078c-11e5-9e4d-6aa5ee329af9.jpg)
**Pressure sensor test board used in this study:** _(clockwise from top left)_ MS5637, ICS20732 (evaluation sample), BMP280, and LPS25H.



The 9 D0F motion sensors are Invensense's [MPU9250](http://store.invensense.com/ProductDetail/MPU9250-InvenSense-Inc/487537/), ST Microelectronics' [LSM9DS0](http://www.st.com/web/en/catalog/sense_power/FM89/SC1448/PF258556), Maxim Integrated's [MAX21100](http://www.maximintegrated.com/en/products/analog/sensors-and-sensor-interface/MAX21100.html) (no magnetometer), and Bosch's [BMX055](http://www.bosch-sensortec.com/en/homepage/products_3/9_axis_sensors_5/ecompass_2/bmx055_1/bmx055).

 ![Motion Sensor Test Board](https://cloud.githubusercontent.com/assets/6698410/7903299/1d514fb8-078c-11e5-858d-d5bdf40d9be2.jpg)

**Motion Sensor test Board used in this study:** _(clockwise from top left)_ BMX055, MPU9250, LSM9DS0, and MAX21100.

Now, this study is not meant to be an exhaustive characterization of every aspect of performance; the manufacturers publish expected performance of these sensors in the respective data sheets and expensive machines are [used to quantify](http://www.vectornav.com/support/library/calibration) specific sensor performance parameters. Nor are we including every reasonable 9 DoF motion sensor solution. Notably absent is ST Microelectronics' newer LSM9DS1, and there are a variety of 6 DoF accel/gyro motion sensors that can be paired with a separate magnetometer to provide a 9 DoF solution. Rather, our purpose here is to answer two questions: Are there significant differences in performance between available 9 DoF motion sensor solutions and, if so, is there any practical effect on the corresponding sensor fusion solution.