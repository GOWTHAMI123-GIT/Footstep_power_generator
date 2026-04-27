# Footstep Power Generator

## Overview

The **Footstep Power Generator** is an innovative renewable energy project that converts mechanical energy from human footsteps into electrical energy. This system can be deployed in high-traffic areas such as railway stations, malls, airports, and sidewalks to generate sustainable electricity while monitoring environmental conditions.

## Features

- **Piezoelectric Energy Harvesting**: Converts footstep pressure into electrical voltage
- **Real-time Monitoring**: Displays generated voltage, temperature, and humidity on LCD screen
- **Environmental Sensing**: Integrated DHT11 sensor for temperature and humidity measurement
- **Relay Control**: Automated switching mechanism for power management
- **Serial Monitoring**: Live data output via Serial Monitor for debugging and analysis

## Hardware Components

| Component | Description |
|-----------|-------------|
| Arduino Uno | Main microcontroller board |
| Piezoelectric Sensors | Converts mechanical pressure to electrical energy |
| DHT11 Sensor | Measures temperature and humidity |
| LCD I2C Display (16x2) | Real-time data visualization |
| Voltage Sensor | Measures generated voltage |
| Relay Module | Power switching control |
| Connecting Wires | Circuit connections |
| Breadboard/PCB | Circuit assembly |

## Circuit Diagram

![Architecture](images/architecture.png)

## Working Model

![Working Model](images/working_model.jpg)

## Pin Configuration

| Pin | Connection |
|-----|------------|
| A0 | Voltage Sensor Input |
| D2 | DHT11 Data Pin |
| D7 | Relay Control Pin |
| I2C (SDA, SCL) | LCD Display |

## Software Requirements

- Arduino IDE
- Libraries:
  - `DHT.h` - For DHT11 sensor
  - `Wire.h` - For I2C communication
  - `LiquidCrystal_I2C.h` - For LCD display

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/GOWTHAMI123-GIT/Footstep_power_generator.git
   ```

2. Open `code/footstep_power.ino` in Arduino IDE

3. Install required libraries via Library Manager:
   - DHT sensor library by Adafruit
   - LiquidCrystal I2C by Frank de Brabander

4. Upload the code to Arduino Uno

5. Connect the hardware components as per the circuit diagram

## Working Principle

1. **Energy Generation**: When a person steps on the piezoelectric sensor, mechanical pressure is converted into electrical energy
2. **Voltage Measurement**: The voltage sensor reads the generated voltage and sends it to Arduino
3. **Data Processing**: Arduino processes the raw voltage and maps it to a display range (1V-3V)
4. **Environmental Monitoring**: DHT11 sensor continuously measures ambient temperature and humidity
5. **Display Output**: All data is displayed on the 16x2 LCD screen in real-time
6. **Relay Operation**: The relay remains active to manage power flow to connected devices

## Output Display

The LCD displays:
- **Line 1**: Generated Voltage (V)
- **Line 2**: Temperature (°C) and Humidity (%)

## Applications

- Railway stations and bus stands
- Shopping malls and commercial buildings
- Airports and metro stations
- Parks and pedestrian walkways
- Educational institutions

## Reports and Documentation

- [Final Report](report/Final_Report.pdf)
- [Group Report](report/Group_Report.pdf)
- [Journal Paper](report/Journal_Paper.pdf)

## Future Enhancements

- Integration with battery storage systems
- IoT connectivity for remote monitoring
- Mobile app for real-time statistics
- Multiple sensor arrays for higher power generation
- Grid connectivity for large-scale deployment

## Contributors

This project was developed as part of academic research in renewable energy systems.

## License

This project is open-source and available for educational and research purposes.

---

**Note**: For any queries or contributions, please open an issue or pull request in this repository.

