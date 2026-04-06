# fence-guard

a hardware module that figures out when someone's messing with an electric fence illegally — and rats them out over SMS before anything bad happens.

---

so here's the thing that started this project. we were in our third year and came across a news report about an elephant that got killed near a forest boundary in Tamil Nadu. not by poachers, not by a vehicle — by an electric fence that someone had quietly wired directly to the mains supply instead of using a proper energizer. the farmer probably thought he was just making it "stronger." the elephant didn't survive.

that stuck with us. and when final year project season came around, we kept coming back to the same question: *why is nobody monitoring these things?*

turns out, there's no affordable hardware out there that actually checks whether a fence is being operated legally. you either trust the operator, or you find out something went wrong after the fact. that seemed like a solvable problem with components we already knew how to use. so we built this.

---

## what it does

an electric fence energizer produces a short pulse — roughly once per second, a few thousand volts, safe if you touch it briefly. that's the *legal* way to run one.

the illegal way is to skip the energizer entirely and connect the wire straight to 230V mains AC. continuous current. no pulse gaps. lethal.

fence-guard sits between the energizer and the fence, watching the voltage and current profile in real time. the moment something looks wrong — wrong frequency, wrong current level, no pulse interval, or someone physically opening the control box — it fires off an SMS.

**five things it watches for:**

- pulse interval collapsing (AC mains connected directly)
- 50 Hz waveform present on the fence line
- voltage exceeding the legal limit
- sustained current above 100 mA for more than a second
- the enclosure lid being opened (reed switch)

---

## hardware

nothing exotic. most of this is stuff you'd find in any electronics lab or order from robu.in for under ₹100 each.

```
ATmega328P (Arduino Uno)     — runs everything
ACS712 current sensor        — watches the fence current
resistor divider (100k/1k)  — scales down fence voltage to ADC range
PC817 optocoupler            — keeps high voltage away from the MCU
SIM800L GSM module           — sends the SMS
16x2 LCD (I2C)               — shows status locally
TP4056 + solar panel (6V/2W) — runs off-grid
7805 regulator               — clean 5V rail
piezo buzzer + LEDs          — local alert
reed switch                  — physical tamper detection
```

total component cost came out to around ₹850. with PCB and enclosure, maybe ₹1400. at production scale, probably under ₹600.

---

## how the detection actually works

### voltage sensing

the fence runs at 3–10 kV. obviously that can't go into an ADC directly. we use a chain of 100kΩ resistors to divide it down to the 0–5V range the ATmega can handle, then pass it through a PC817 optocoupler for isolation. there's also a small RC filter before the ADC input to smooth out the switching noise.

10-bit ADC gives us 1024 steps across 5V. that's more than enough to tell a 1 Hz pulse waveform from a 50 Hz sine wave.

### current sensing

the ACS712 goes in series with the return path of the fence. it outputs 2.5V at zero current, and deviates proportionally. in normal operation, you'd see brief current spikes during each pulse — maybe 10–50 mA. if that current is flowing continuously and staying above 100 mA, something's wrong.

### pulse timing

Timer1 on the ATmega is configured in input capture mode. it timestamps every rising edge it sees on the voltage sense channel. the interval between edges should be close to 1000ms for a standard energizer. if that interval drops below 200ms — or disappears entirely — that's condition T1 firing.

for 50 Hz detection (T2), we count zero-crossings per second. 50 Hz means ~100 zero-crossings per second. a normal fence pulse at 1 Hz means 2. that's a pretty obvious difference.

---

## folder structure

```
fence-guard/
├── firmware/
│   ├── fence_guard.ino          ← main sketch
│   ├── tamper_detection.cpp     ← the five detection conditions
│   ├── gsm_handler.cpp          ← AT command wrappers for SIM800L
│   └── config.h                 ← thresholds, phone numbers, location ID
├── hardware/
│   ├── schematic.pdf
│   ├── bom.csv
│   └── pcb_layout.pdf
├── docs/
│   └── project_report.docx
└── README.md
```

---

## setting it up

before flashing, open `config.h` and fill in your details:

```cpp
#define LOCATION_ID             "FARM-NORTH-01"
#define ALERT_NUMBER_1          "+91XXXXXXXXXX"
#define ALERT_NUMBER_2          "+91XXXXXXXXXX"   // optional, forest dept etc.
#define ALERT_NUMBER_3          "+91XXXXXXXXXX"   // optional

// detection thresholds — tune these after calibrating to your energizer
#define VOLTAGE_MAX_ADC         900
#define CURRENT_TAMPER_MA       100
#define PULSE_MIN_INTERVAL_MS   200
#define REPEAT_ALERT_MS         600000            // re-alert every 10 min
```

the location ID ends up in the SMS body, so if you're deploying multiple units you can tell them apart.

---

## what the SMS looks like

```
[FENCE ALERT] Unauthorized use detected at FARM-NORTH-01.
Condition: AC Mains Detected (T1). Time: 22:14 06/04/2026.
Please take immediate action.
```

if the condition persists, it resends every 10 minutes until someone resets the device physically. GSM delivery in testing averaged about 8 seconds from detection to message received.

---

## test results

we ran 30 trials per scenario in the lab using a function generator and a variac to simulate fence and mains signals. actual high-voltage behavior was extrapolated — we obviously couldn't run 10 kV in the college lab.

| scenario | accuracy | avg response |
|---|---|---|
| AC mains connected directly | 96.7% | 1.2 s |
| 50 Hz waveform on fence line | 93.3% | 1.8 s |
| voltage over legal limit | 100% | 0.8 s |
| sustained high current | 90.0% | 2.1 s |
| enclosure lid opened | 100% | 0.3 s |
| **overall** | **96.0%** | **1.24 s** |

the T4 misses were cases where brief load-variation spikes on the fence tripped the threshold. in hindsight, a debounce window of a few hundred milliseconds would fix most of those without adding much latency.

---

## known issues / honest limitations

- voltage sensing calibration is specific to the resistor divider you build. yours will need recalibrating.
- T4 (sustained current) has the highest false-negative rate in noisy environments. the threshold in `config.h` might need tuning.
- the high-voltage side was only physically tested up to 1 kV equivalent. the math scales up, but we couldn't verify it directly.
- no GPS. the SMS tells you *which* unit triggered but not exact coordinates — matters for long perimeter fences.
- SIM800L is 2G. if you're in an area that's gone 2G-sunset, this won't work. look into SIM7600 as a drop-in alternative.

---

## things we want to add next

- [ ] swap SIM800L for a LoRa module so it works without a SIM card
- [ ] GPS for coordinate-based alerts on large installations
- [ ] SD card logging for tamper evidence (useful if it goes to court)
- [ ] analog multiplexer (CD4051) to watch up to 8 fence lines from one unit
- [ ] look into running a small anomaly detection model on the waveform data — the ADC samples contain more information than just the thresholds we're checking

---

## power

runs off a 6V/2W solar panel charging a Li-ion cell through a TP4056 module. the 7805 takes care of the rest. idle draw is around 85 mA with the LCD backlight on.

this was a deliberate choice — the worst illegal fence modifications happen in areas where there's no grid connection, so a solar-powered monitor is the only thing that actually makes sense.

---

## who made this

**Shasthi Hari T**

---

## license

MIT. do whatever you want with it — especially if you're working on wildlife protection or rural safety stuff.

---

if you're building something related or ran into a similar problem, feel free to open an issue. we don't promise quick responses but we do check.
