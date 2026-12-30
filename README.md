RT-Spark Workspace Monitoring System
A real-time embedded IoT monitoring system built using the RT-Spark STM32F407ZGT6 microcontroller and FreeRTOS. It collects environmental and motion data through multiple sensors and transmits JSON telemetry over USART1 to a Python serial bridge. The data is stored in InfluxDB using Docker Compose and displayed through Grafana dashboards for real-time monitoring.

Hardware and Firmware Stack
- Microcontroller: RT-Spark STM32F407ZGT6
- Clock Speed: 168 MHz using HSI and PLL
- RTOS: FreeRTOS
- Sensors: AP3216C, ICM20608, and AHT10
- Communication: USART1 at 115200 baud
- Programming and Build: PlatformIO
- Data Processing: Python Serial Bridge
- Database: InfluxDB
- Container Management: Docker Compose
- Visualization: Grafana
- 
How the System Works
1. Firmware: The STM32F407ZGT6 runs FreeRTOS and collects sensor readings through software I2C communication.
2. Sensor Monitoring: The AP3216C measures ambient light, while the ICM20608 collects acceleration and gyroscope data. The AHT10 temperature and humidity readings are currently disabled through a fallback mechanism.
3. Serial Communication: Sensor readings are formatted into JSON data and transmitted through USART1 at 115200 baud.
4. Data Ingestion: A Python bridge reads incoming serial data from COM6 and sends the measurements to InfluxDB.
5. Database Management: InfluxDB stores the collected telemetry under the rtspark_telemetry bucket.
6. Data Visualization: Grafana displays live sensor readings and trends through the RT-Spark Workspace Monitor dashboard.
   
Key Features
- Real-time sensor data collection.
- FreeRTOS-based embedded processing.
- Multi-sensor monitoring.
- JSON-based serial communication.
- Automated database storage.
- Live Grafana dashboard visualization.
- Docker-based service deployment.
