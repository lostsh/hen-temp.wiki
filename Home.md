# Welcome to the hen-temp wiki!

This project aims to provide a solution allowing to monitor, study and devaluate the evolution of the temperature, and the humidity level of a poultry house.

_To develop this project, we made certain technical choices in terms of material, as well as in functional terms with the aim of opening the solution to the widest possible audience, and bringing the greatest possible flexibility for them. allow to adapt to many environments._

**overall working principle:**

An on-board card periodically sends the temperature and humidity readings to the url of the github repository. 

The latter is provided with a *"Github Actions"* task which intercepts the corresponding `POST` request, which adds the values to the database, then which commits the modification.

Secondly, the website reads the data from the data file, and displays graphs, tables and other statistics.

## Physical design

### components
- **NodeMcu** / **ESP2268** / Arduino Nano V3.0 / Arduino MKR Wifi 1010
- **DHT11** : Please note, DHT11 cannot withstand temperatures below 0 ° C, if you want to measure this kind of temperature, use a DHT22 type sensor

### box
|   V1.0   |   V1.1   |
|:--------:|:--------:|
|![V1.0](https://pbs.twimg.com/media/EspATpXXAAEWwKE?format=jpg&name=small)|![V1.1](https://pbs.twimg.com/media/EspATd2W8AUVWFi?format=jpg&name=small)|

|Version|Description|
|---|---|
| V1.0 | in this first one can see that the use of a simple cardboard box does not hinder the good functioning of the system, although distracting everything works correctly |
| V1.1 | the second version, more ergonomic, more efficient and ... less ugly? Allowing easy access to the power supply unit, effectively isolates the power supply (which risks heating up and consequently altering the temperature measurements) from the sensor itself. It will be noted that holes have been drilled to allow free circulation of the air flow, so as not to distort the measurement of humidity. To avoid an accumulation or an excess of dew, an evacuation circuit is located above (in other words, small holes). |

## Functional and software design

### embedded program
For the moment the program of the on-board card (node mcu, arduino ...) is only in its first test version, however it remains functional.

**Principle:**

every hour, the temperature and humidity are recorded, then they are sent in a POST request intended for the github repository.

**Evolution:**

Power management so that it consumes almost no energy during the time of non-activity (via a SIGALARM system or others)

Sotcker the results of the day or the week in memory, then upload them as a package, connecting to the network, in case of failure provide a backup of two or three cycle sotckage.

### reception, interpretation and interface program