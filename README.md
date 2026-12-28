# Solar-powered environment monitor

**Measures temperature, humidity and air quality, then sends the readings online through the mobile network, powered by the sun**

![Animation: the prototype, batteries in series while sending, batteries in parallel while charging from solar, and real readings](assets/overview.gif)

Wi-Fi and power lines aren't available everywhere. This device needs neither. It runs on solar-charged batteries and sends data through a 2G SIM card, so it can work anywhere with mobile coverage.

We built it for **EEE 416, Microprocessor and Embedded Systems Laboratory**, at BUET in 2022.

🎬 **[Watch the demonstration](https://www.youtube.com/watch?v=nGtinTxx40Q)** · 📄 **[Read the report](docs/Project_Report.pdf)** · 💻 **[See the code](firmware/environment_monitor/environment_monitor.ino)** · 🧊 **[Open the 3D board model](https://a360.co/3AtCiU9)**

## How it works

The device repeats this cycle about every 3 minutes:

1. 🔌 **Wake up.** The relays connect the batteries to the GSM module and sensors.
2. 🌡️ **Measure.** The Arduino reads the temperature, humidity and air quality.
3. 📡 **Send.** The GSM module uploads the readings to [ThingSpeak](https://thingspeak.com), which plots them.
4. ☀️ **Recharge.** The relays switch the batteries over to solar charging for 1 minute.

## The main challenge: power

The GSM module needs a burst of current when it joins the network. We measured almost 0.8 A, which one battery couldn't supply. Two batteries in series could, but our charging module can't charge batteries in series.

**Our solution** was to let three relays change the battery connection:

| Mode | Battery connection | Why |
|---|---|---|
| Sending data | In series | Enough power for the GSM module |
| Charging | In parallel | Safe for the charging module |

A third battery powers the Arduino, so it can control the relays the whole time.

![Relay wiring that switches two batteries between series and parallel](assets/design/relay_wiring.png)

## The hardware

| Front | Top |
|---|---|
| ![Prototype from the front, with the gas sensor, GSM module and temperature sensor](assets/prototype_front.jpg) | ![Prototype from above, with batteries and solar panels](assets/prototype_top.jpg) |

| Part | Purpose |
|---|---|
| Arduino Uno | Controls everything |
| DHT11 | Measures temperature and humidity |
| MQ135 | Estimates air quality |
| SIM900A | Sends data through the mobile network |
| 4-channel relay board | Switches the batteries between modes |
| Two 6 V solar panels | Charge the batteries |
| Two TP4056 modules | Control the charging |
| Three LiPo batteries | One for the Arduino, two for the GSM module and sensors |
| Boost converter and 7805 regulators | Provide steady voltages |

![Block diagram of the whole system](assets/design/block_diagram.png)

We also designed a circuit board that fits on top of the Arduino. See the **[schematic](assets/design/schematic.png)**.

<img src="assets/design/pcb_3d.png" width="480" alt="3D view of the custom circuit board">

## Results

These readings come from our trial on 27 and 28 August 2022.

| Temperature | Humidity | Air quality |
|---|---|---|
| ![Temperature chart](assets/results/temperature.png) | ![Humidity chart](assets/results/humidity.png) | ![Air quality chart](assets/results/air_quality.png) |

The device measured, sent and plotted all three values. We didn't compare them with calibrated instruments, so treat the air quality values as estimates.

## Cost

One prototype costs **6,385 Tk**. We estimated about 4,788 Tk per unit in mass production.

<details>
<summary>Cost of each part</summary>

| Part | Quantity | Cost (Tk) |
|---|---:|---:|
| LiPo battery | 3 | 3,000 |
| Arduino Uno | 1 | 800 |
| SIM900A GSM module | 1 | 800 |
| 6 V solar panel | 2 | 560 |
| 4-channel relay board | 1 | 250 |
| Circuit board printing | 1 | 230 |
| MQ135 sensor | 1 | 160 |
| DHT11 sensor | 1 | 155 |
| 7805 regulator | 3 | 150 |
| Boost converter | 1 | 120 |
| TP4056 charging module | 2 | 100 |
| Capacitor | 2 | 40 |
| Pin headers | 3 | 20 |
| **Total** | | **6,385** |

</details>

## Use the code

1. Create a channel on [ThingSpeak](https://thingspeak.com) with three fields: temperature, humidity and air quality.
2. In the Arduino IDE, install the **DHT sensor** and **MQ135** libraries.
3. Open `environment_monitor.ino` and replace `YOUR_WRITE_API_KEY` with your channel's write key. Don't upload your real key to GitHub.
4. Change `airtelgprs.com` to your mobile operator's APN.
5. Choose **Arduino Uno** and upload.

| Arduino pin | Connects to |
|---|---|
| 2, 3 | GSM module |
| 5, 6, 7 | Relays 1, 2 and 3 |
| A1 | MQ135 |
| A2 | DHT11 |

## Team

Monirul Islam, Fariza Siddiqua, Shuvro Chowdhury and A F M Mahfuzul Kabir

Department of Electrical and Electronic Engineering, Bangladesh University of Engineering and Technology (BUET)

The circuit board design files are in the team's [original repository](https://github.com/Kabir5296/EnvironmentalMonitoringSystem).
