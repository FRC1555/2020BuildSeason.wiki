ADXRS450 Gyro Board for FIRST Robotics

It plugs directly into the SPI port on the RoboRIO and libraries are already included in WPILib - all you have to do is declare it in your robot code and use it!

FRC Gyro with Chip Select Jumper (Rev. B)
This version of the gyro board was available for the 2017 and 2018 FRC seasons. The accelerometer was removed in favor of a jumper that allows you to configure the Chip Select (CS) pin used to communicate with the sensor. This change allowed users to have other sensors (or SPI peripherals) on the bus without the gyro interfering. To use the libraries built into WPILib without any changes, the jumper should be installed as shown in the image to the left. If you want to use a different setting, you will need to change the Chip Select (CS) pin address in your robot code. The sections below detail how to do this for each of the three supported languages.

[ADXRS450 Gyro in Java](https://wiki.analog.com/first/adxrs450_gyro_board_frc/java)

[WPILib ](https://docs.wpilib.org/en/latest/docs/software/sensors/gyros-software.html)

