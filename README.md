# Thermal-Monitoring
# Arduino Temperature Monitor with LED Alerts

A simple yet effective temperature monitoring system using Arduino and LM35 temperature sensor with visual LED indicators and serial communication.

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat&logo=Arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## 🌡️ Features

- **Real-time Temperature Monitoring**: Continuous reading from LM35 sensor
- **Dual LED Indicator System**: 
  - LED1: Normal operation indicator
  - LED2: Temperature threshold alert (blinking)
- **Serial Communication**: Temperature data output at 9600 baud
- **Configurable Threshold**: Easy adjustment of alert temperature
- **Low Latency**: 250ms refresh rate for responsive alerts

## 🔧 Hardware Requirements

### Components
- **Arduino Board** (Uno, Nano, Mega, or compatible)
- **LM35 Temperature Sensor** (Analog output)
- **2x LEDs** (any color - recommended: Green for normal, Red for alert)
- **2x 220Ω Resistors** (for LED current limiting)
- **Breadboard** and jumper wires
- **USB Cable** for programming and power

### Pin Configuration

| Component | Arduino Pin | Description |
|-----------|-------------|-------------|
| LM35 Output | A0 | Analog temperature reading |
| LED 1 (Normal) | Digital 7 | Normal operation indicator |
| LED 2 (Alert) | Digital 9 | Over-temperature alert |
| LM35 VCC | 5V | Sensor power supply |
| LM35 GND | GND | Ground connection |

## 📐 Circuit Diagram

```
LM35 Temperature Sensor:
  Pin 1 (VCC)  →  Arduino 5V
  Pin 2 (OUT)  →  Arduino A0
  Pin 3 (GND)  →  Arduino GND

LED Connections:
  LED1 (+) → 220Ω Resistor → Arduino Pin 7
  LED1 (-) → Arduino GND
  
  LED2 (+) → 220Ω Resistor → Arduino Pin 9
  LED2 (-) → Arduino GND
```

### Schematic Representation
```
        Arduino
         ┌─────┐
    5V ──┤     ├── D7 ──[220Ω]──LED1──┐
   GND ──┤     ├── D9 ──[220Ω]──LED2──┤
         │     │                      GND
    A0 ──┤     │
         └─────┘
           │
        LM35
      ┌────┴────┐
   VCC│ OUT│GND │
      1   2    3
```

## 💻 Software Setup

### Arduino IDE Installation

1. **Download Arduino IDE**
   - Visit [arduino.cc/software](https://www.arduino.cc/en/software)
   - Install the latest version for your OS

2. **Connect Arduino Board**
   - Connect via USB cable
   - Select correct board: `Tools > Board > Arduino Uno` (or your model)
   - Select correct port: `Tools > Port > COM#` (Windows) or `/dev/ttyUSB#` (Linux)

### Upload Code

1. **Open Arduino IDE**
2. **Copy and paste the code** from `temperature_monitor.ino`
3. **Click Upload** (→ button) or press `Ctrl+U`
4. **Open Serial Monitor** (Tools > Serial Monitor) or press `Ctrl+Shift+M`
5. **Set baud rate** to `9600`

## ⚙️ Configuration

### Adjusting Temperature Threshold

Change the threshold value in the code (default: 25.5°C):

```cpp
const float threshold = 25.5;  // Change to your desired temperature in °C
```

**Examples:**
- Room temperature alert: `threshold = 22.0`
- Server room monitoring: `threshold = 28.0`
- Incubator monitoring: `threshold = 37.0`

### Changing Alert Blink Rate

Modify the delay values (default: 250ms):

```cpp
delay(250);  // Change value for faster/slower blinking
```

### Pin Reassignment

If you need to use different pins:

```cpp
const int tempPin = A0;     // Change to A1, A2, etc.
const int led1 = 7;         // Change to any digital pin
const int led2 = 9;         // Change to any digital pin
```

## 📊 Operating Modes

### Normal Mode (Temperature ≤ Threshold)
- ✅ LED1: **ON** (solid)
- ⭕ LED2: **OFF**
- 📡 Serial: Outputs current temperature

### Alert Mode (Temperature > Threshold)
- ⭕ LED1: **OFF**
- 🚨 LED2: **BLINKING** (250ms intervals)
- 📡 Serial: Outputs current temperature

## 🎯 Use Cases

- **Home Environment Monitoring**: Room temperature tracking
- **Server Room Alerts**: Overheating detection
- **Laboratory Equipment**: Incubator/reactor monitoring
- **Food Storage**: Refrigerator/freezer temperature checks
- **Greenhouse Monitoring**: Plant environment control
- **HVAC Systems**: Temperature regulation feedback
- **Educational Projects**: Arduino learning and prototyping

## 📈 Understanding the Code

### Temperature Calculation

The LM35 outputs **10mV per degree Celsius**:

```cpp
int analogValue = analogRead(tempPin);          // Read ADC value (0-1023)
float voltage = analogValue * (5.0 / 1023.0);  // Convert to voltage (0-5V)
float tempC = voltage * 100;                    // Convert to temperature (°C)
```

### Conversion Formula
- **ADC Resolution**: 10-bit (0-1023)
- **Reference Voltage**: 5V
- **LM35 Scale**: 10mV/°C → Multiply by 100 to get °C

**Example:**
- 25°C → 250mV → ADC value ≈ 51 → `51 × (5.0/1023) × 100 = 25°C`

## 🔍 Troubleshooting

### No Serial Output
- Check baud rate is set to **9600** in Serial Monitor
- Verify USB cable connection
- Ensure correct COM port is selected

### Incorrect Temperature Readings
- **Too High**: Check LM35 connections (VCC, GND, OUT)
- **Fluctuating**: Add 0.1µF capacitor between LM35 OUT and GND
- **Always 0**: Check analog pin connection

### LEDs Not Working
- Verify LED polarity (longer leg = positive/anode)
- Check resistor values (220Ω recommended)
- Confirm digital pin connections
- Test LEDs with simple blink sketch

### Temperature Offset
- LM35 can have ±0.5°C accuracy tolerance
- Calibrate by comparing with known thermometer
- Adjust threshold accordingly

## 📊 Serial Monitor Output

Expected output format:
```
25.5
25.6
25.7
26.1
26.3
...
```

Each line represents temperature in °C, updated every 250ms.

## 🚀 Future Enhancements

Potential upgrades for this project:

- [ ] LCD display for standalone operation
- [ ] Data logging to SD card
- [ ] WiFi connectivity with IoT integration
- [ ] Multiple temperature sensors
- [ ] Buzzer for audible alerts
- [ ] Temperature graphing on serial plotter
- [ ] Fahrenheit conversion option
- [ ] Mobile app integration
- [ ] EEPROM threshold storage
- [ ] Web server for remote monitoring

## 📝 Code Comments

For detailed explanation of each line, refer to the commented version:
```cpp
// Uncomment the line below to enable debug output
// Serial.println(analogValue);  // Raw ADC value
// Serial.println(voltage);      // Voltage in V
```

## 🤝 Contributing

Contributions are welcome! Ideas for improvements:
- Add more sensor support (DHT22, DS18B20)
- Implement temperature averaging
- Create PCB design
- Add enclosure design files

## 📄 License

This project is licensed under the MIT License - free to use, modify, and distribute.

## 👤 Author

**Amey**
- LinkedIn: [linkedin.com/in/amey1way](https://www.linkedin.com/in/amey1way/)

## 🙏 Acknowledgments

- Arduino Community for extensive documentation
- LM35 temperature sensor by Texas Instruments
- Open-source hardware community

## 📚 Additional Resources

- [LM35 Datasheet](https://www.ti.com/lit/ds/symlink/lm35.pdf)
- [Arduino Language Reference](https://www.arduino.cc/reference/en/)
- [Serial Communication Tutorial](https://www.arduino.cc/en/Reference/Serial)
- [Arduino Analog Input Guide](https://www.arduino.cc/en/Tutorial/AnalogInput)

## 📞 Support

For questions or issues:
- Open an issue on GitHub
- Contact via LinkedIn
- Check Arduino forums

---

**Last Updated**: October 2025

💡 **Tip**: Test the system by gently heating the LM35 sensor with your finger to trigger the alert!
