# SylvaOS

**SylvaOS** is an automated plant care dashboard by **[@mlaoruk](https://github.com/mlaoruk)**, **[@Royal-Ibu](https://github.com/Royal-Ibu?tab=repositories)**, KarthikeyaV-26, and MFBAOHCMON. It pairs soil telemetry and watering controls with 30 FPS browser-based Leaf Vision for houseplants, bonsai, terrariums, and other botanical hobbies.

<img width="1024" height="1024" alt="sylvaos logo" src="https://github.com/user-attachments/assets/bbd69746-7b15-413a-a72c-a8a99d7c1a46" />

### Website Homepage
<img width="1536" height="764" alt="image (2)" src="https://github.com/user-attachments/assets/e6a6388b-9ada-447e-a731-9b42fab4afb4" />

<img width="1905" height="657" alt="image (1)" src="https://github.com/user-attachments/assets/94bcb207-8393-46f7-b2ec-2df54292b0ea" />

### Hardware Schematic
<img width="494" height="202" alt="Screenshot 2026-12-12 211959" src="https://github.com/user-attachments/assets/c183417b-6549-4532-abae-ad7e3122a18e" />

### V1 Prototype
<img width="485" height="362" alt="Screenshot 2026-12-12 211303" src="https://github.com/user-attachments/assets/640eeccf-60b0-42cd-ab6b-6c026fbb10f2" />


## Hardware

- BBC micro:bit V2
- SparkFun gator:bit v2.0
- SparkFun gator:soil
- Two 3 V submersible DC pumps
- Two suitable MOSFET/transistor driver channels (or a dual motor driver), an external 3 V pump supply, and flyback protection if it is not built into the driver

### Wiring

- Connect gator:soil **SIG** to micro:bit **P0**, **GND** to ground, and **PWR** to **P1** (the firmware switches sensor power on P1 to reduce probe corrosion). For always-on sensor power, PWR may use 3.3 V instead; keep ground common.
- Connect each pump through a driver channel controlled by **P8** and **P16**. Use the separate 3 V supply for pump power and connect its ground to micro:bit ground. Do not power pumps directly from micro:bit GPIO pins. Fit flyback diodes unless the driver includes them.

## Flash the firmware

1. Open [Microsoft MakeCode for micro:bit](https://makecode.microbit.org/) and create a micro:bit project.
2. Switch to **JavaScript** and replace the editor contents with [`firmware/microbit-sylvaos.ts`](firmware/microbit-sylvaos.ts).
3. Download the compiled `.hex` file and copy it to the `MICROBIT` drive while the board is connected by USB.

The firmware reports `DATA:<moisture>,<temp>,<light>,<threshold>,<autoMode>` over USB serial at 115200 baud. The micro:bit light sensor value is its raw 0–255 reading.

## Run the dashboard

From the project directory, start a local server:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in Chrome. A local HTTP origin enables the dashboard’s Web Serial and webcam features; connect the micro:bit over USB and grant camera access when prompted.

## Optional Gemini diagnosis

Enter a Gemini API key in the dashboard to enable Gemini 2.5 Flash plant diagnosis and threshold recommendations. The key is optional; the dashboard can use its local optical and sensor heuristic without it. Keep API keys private and out of committed files.
