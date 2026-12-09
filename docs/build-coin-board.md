> [!IMPORTANT]
> **This project has moved.** Coin Return is now at **[github.com/InaccurateLabs/Coin-Return](https://github.com/InaccurateLabs/Coin-Return)**. This copy is no longer updated.

[Home](../README.md) · [1 · Get a board](board.md) · **2 · Parts & assembly** · [3 · Flash & test](flashing.md) · [4 · Set up & use](setup.md)

# Build the Coin Return board (v1), step by step

> **Built and working with one payphone.** This page is for the Coin Return v1 board only. How it works,
> every connector and jumper, and the first power-up are in the
> [board reference](hardware-coin-board.md); read its
> [safety section](hardware-coin-board.md#safety-first-high-voltage) first.

From a board that arrives from JLCPCB with its surface-mount parts on to a board ready for its
first power-up. You order the board and have JLCPCB place the small parts
([ordering](hardware-coin-board.md#8-ordering-and-building)), then buy the larger parts below
and solder them yourself.

> ⚠️ **This board makes up to 119 V DC and stores it in a 220 µF capacitor (C1).** Build it
> with the 5 V supply disconnected, leave **J14 (the HV boost) without a shunt** until
> everything else works, and discharge C1 before you touch the board after any test. Details:
> [safety](hardware-coin-board.md#safety-first-high-voltage).

## 1. Choose your build

| Choice | Options |
|---|---|
| **Cable to the main board** | J6 (a 5-pin 2.54 mm header) or J1 (JST XH 5-pin): the same five signals, fit whichever suits your cable |
| **Relay connector** | J2 (Molex KK 396 plug, for the phone's own cable) or J11 (screw terminal, 5.08 mm), not both |
| **Coin switch connector** | J3 (Molex KK 396 plug, for the phone's own cable) or J12 (screw terminal, 2.54 mm; adds the fourth coin input), not both |
| **Relay type** | a high-voltage relay such as the HD550002C needs the J14 shunt and one of the J7-J9 settings; 12-24 V coils leave J14 empty. A two-coil relay also needs J10 and J11 |
| **ADS1115 (U4)** | optional: it only adds readings (HV, the 20 V rail, firing current). Fit it in a socket so it can be swapped |

## 2. Tools

- Soldering iron with a fine tip, and solder
- Flush cutters
- Multimeter (continuity and DC volts, and rated for the high voltage if you'll probe C1)
- Tweezers, and a magnifier or a USB microscope for the surface-mount parts
- Flux, for the surface-mount parts and the SOIC-8 chip
- A current-limited 5 V supply for the first power-up

## 3. Components needed · about $12 from DigiKey + $2 from AliExpress

JLCPCB places everything else. These are the parts you buy and solder, for one v1 board.
DigiKey prices are quantity 1 from the November 2026 order, before shipping (about $5).
Check stock and price on each page before ordering.

| | Qty | Component | DigiKey | AliExpress | Notes |
|---|---:|---|---|---|---|
| | 1 | **U3** UC3843BD1R2G, SOIC-8 | [UC3843BD1R2G](https://www.digikey.com/en/products/detail/onsemi/UC3843BD1R2G/921714) $0.71 | | Stage 2 controller. ST's UC3843BD1 is the same. Not the UCC28C43 (20 V VDD max), UC3843AD (14-pin), UC3842 (16 V start) or UC3844/5 (50 % duty) |
| | 1 | **D3** SMBJ130A, SMB | [SMBJ130A](https://www.digikey.com/en/products/detail/littelfuse-inc/SMBJ130A/688304) $0.57 | | HV clamp TVS, **polarized** |
| | 1 | **F1** 1812L110PR, 1812 | [1812L110PR](https://www.digikey.com/en/products/detail/littelfuse-inc/1812L110PR/267851) $0.55 | | PTC fuse, 1.1 A hold. No polarity |
| | 4 | **C5, C7, C14, C20** 100 µF 50 V, 8 × 10.5 mm | [UCD1H101MNL1GS](https://www.digikey.com/en/products/detail/nichicon/UCD1H101MNL1GS/2549678) $0.58 ea | | Nichicon aluminium electrolytic (not polymer or ceramic), **polarized**, surface-mount |
| | 1 | **C1** 220 µF 200 V, 18 × 26.5 mm, 7.5 mm leads | [UCS2D221MHD](https://www.digikey.com/en/products/detail/nichicon/UCS2D221MHD/4991877) $3.08 | | Nichicon, through-hole, **polarized**. The tallest part on the board |
| | 1 | **K1** Panasonic TX2-5V, DPDT relay | [TX2-5V](https://www.digikey.com/en/products/detail/panasonic-industry/TX2-5V/251803) $1.95 | | Through-hole. The Omron G6S-2 DC5 fits the same footprint |
| | 1 | **J2** Molex 0026604030, KK 396, 3-pin | [0026604030](https://www.digikey.com/en/products/detail/molex/0026604030/96502) $0.35 | | Coin relay cable. Friction-lock ramp |
| | 1 | **J3** Molex 0026604040, KK 396, 4-pin | [0026604040](https://www.digikey.com/en/products/detail/molex/0026604040/197447) $0.44 | | Coin switch cable. Friction-lock ramp |
| | 1 | **J1** JST B5B-XH-A, 5-pin, 2.50 mm | [B5B-XH-A](https://www.digikey.com/en/products/detail/jst-sales-america-inc/B5B-XH-A-LF-SN/1530483) $0.22 | | Main board cable. Or fit J6 (plain pin header) instead |
| | 1 | **U4 socket** 1 × 10 female header | [PPTC101LFBN-RC](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PPTC101LFBN-RC/810149) $0.74 | | Sullins. Optional (U4 is optional) |
| | 1 | **U4** ADS1115 module | | [ADS1115 module](https://www.aliexpress.us/item/3256806547330256.html) $1.80 | Optional: adds HV, 20 V and current readings. A breakout with a 10-pin header |
| | 1 | **J11** 3-pin screw terminal, 5.08 mm (optional) | | [screw terminals](https://www.aliexpress.us/item/3256809025211496.html) $0.10 | Relay cable alternative to J2. Same listing has 5-pin |
| | 1 | **J12** KF128-2.54-5P screw terminal (optional) | | [KF128-2.54](https://www.aliexpress.us/item/3256801737987839.html) $0.10 | Coin input alternative to J3, adds coin 4 |
| | | **J7-J9, J10, J14** pin headers + shunts | | | 2.54 mm, from generic stock. **Don't fit any shunt yet** |
| | | **J13** 1 × 3 pin header (optional) | | | Spare analog input |

The phone's own plugs mate with J2 and J3 (a Molex KK 396 housing and crimps). If you build a
cable instead, match the housing to the header you chose.

**v2 differences:** the v2 board replaces the single 220 µF C1 with two smaller 120 µF / 200 V
caps in parallel (Chemi-Con EPAG201ELL121MJ40S, 10 × 20 mm, 5 mm leads), and C5/C7/C14/C20
change from SMD to through-hole radial (Nichicon UVR1H101MPD, 8 mm dia, 3.5 mm leads,
[DigiKey](https://www.digikey.com/en/products/detail/nichicon/UVR1H101MPD/588848)).

The surface-mount parts JLCPCB places (U1, U2, the MOSFETs, diodes, inductors, resistors and
small capacitors) are listed in the
[BOM](https://github.com/sdylewski/Analog-Redial/blob/main/PayPhone/Payphone_coin_board_v1/jlcpcb/production_files/BOM-Payphone_coin_board_v1.csv).

## 4. Before you start

Look the board over. The fab has placed the small parts. Find the outlines for the seven parts
you fit yourself in the surface-mount group (**U3, D3, F1, C5, C7, C14, C20**; they're left
off so JLCPCB doesn't charge Extended-part fees) and the through-hole ones.

**Component directions.** Several parts only work one way round. The photos below show how they
sit on a finished board, but **check each part against the silkscreen and the schematic
yourself before you solder it**: a part fitted backwards is hard to take off, and on this board
a backwards capacitor or diode can fail loudly.

## Steps

Lowest parts first, tallest last, so the board sits flat on the bench while you solder. For
each part: place it, check it's flat and the right way round, solder one pad or pin, check
again, then solder the rest.

### Step 1: F1, the fuse

F1 is the 1812 part beside the 5 V input, between the pin header and C5. It has no polarity.
Tin one pad, set the fuse on it, and solder the other pad.

![F1 fitted between the pin header and the C5 and C20 outlines](../PayPhone/docs/pics/build-coin-board/coin-F1.png)
*F1 fitted (marked E110). C5 and C20 sit beside it, with their + marks toward the top of the photo*

### Step 2: U3, the UC3843 (SOIC-8)

Find the U3 outline (stage 2, beside L2 and Q6). **Pin 1 is marked by a dot on the chip and
by the corner on the silkscreen.** Line the dot up with pin 1, tack one corner pin, check
that all eight pins sit on their pads, then solder the rest with flux. Check for bridges
between pins with the magnifier.

![U3 fitted, with its pin-1 dot at the top left](../PayPhone/docs/pics/build-coin-board/coin-U3.png)
*U3 fitted: the pin-1 dot is at the top left of the chip*

### Step 3: D3, the SMBJ130A TVS diode

D3 clamps the high voltage if the feedback loop fails. It's **polarized: the band (stripe)
marks the cathode, which goes to HV**, the side toward C1 and the high-voltage resistors. The
other end goes to GND. Check it against the D3 outline on the board and the schematic.

![D3 fitted with its band toward the top, beside L2 and the high-voltage resistors](../PayPhone/docs/pics/build-coin-board/coin-D3.png)
*D3 fitted: the stripe is at the top end of the diode, toward the HV side. D2 (below it) is placed by JLCPCB*

### Step 4: the 100 µF capacitors (C5, C7, C14, C20)

Surface-mount aluminium electrolytics. They're **polarized**: the **+** side is marked on the
silkscreen (the corner or the "+"), and the cap's own marking (a bar or a cut corner on the
base) is the **negative** side. The positive pads connect to +5 V (C5, C20) and the 20 V
rail (C7, C14); the negative pads connect to GND. Solder one pad, check the can sits flat
and straight, then the other.

### Step 5: the pin headers and shunt posts

J7, J8, J9, J10 and J14 are 2-pin headers; J13 is 3-pin; J6 is 5-pin (if you're using it
rather than J1). Push each in from the top, solder one pin, check it's square, then the
other. **Don't fit any shunt yet.**

### Step 6: connectors

Fit the connectors you chose in [section 1](#1-choose-your-build):

- **J2** (relay, KK 396 3-pin) or **J11** (relay, 5.08 mm screw terminal)
- **J3** (coin switches, KK 396 4-pin) or **J12** (coin inputs, 2.54 mm screw terminal)
- **J1** (JST XH 5-pin) if you're not using the J6 header

Check each one sits flat on the board before soldering. Put the screw terminals' wire
openings on the side where you'll bring the wires in.

> **Errata — J3 (v1 only):** the KK 396 header for J3 must be fitted **with its polarizing
> wall facing the opposite direction from the silkscreen**. The silkscreen outline is
> reversed. If you fit it as drawn, the phone's plug won't reach: it hits the wall
> instead of sliding over it. Turn the header 180° from the outline, so the wall faces
> the board edge, and the plug slides on from outside. The pin order stays the same
> (pin 1 is still pin 1). J2 is correct as drawn; only J3 is affected. This is fixed
> on the v2 board.

### Step 7: U4's socket, then U4 (optional)

Solder the 1 × 10 socket, then plug in the ADS1115 module with its pin labels matching the
silkscreen. Leave it unplugged while you do the first checks if you like: the board works
without it.

### Step 8: K1 and C1, the tallest parts

**K1**, the relay: line up its marked end (pin 1) with the outline's, and check it sits
flat before you solder it from the back.

**C1**, the 220 µF 200 V capacitor, is **polarized**: the **negative** side (the stripe
down the can, and the shorter lead) goes to the pad marked GND. A backwards C1 charged to
119 V can burst. Check twice, then solder, and trim the leads.

## 5. Check before power

1. **Bridges:** look for solder joining neighbouring pins, above all on U3 (SOIC-8), the KK
   headers and the ADS1115 socket.
2. **Polarity:** D3's band toward HV; C5, C7, C14, C20 and C1 with the negative side to GND; U3's
   dot at pin 1.
3. **Shorts:** with the meter on continuity and **no power connected**, +5 V to GND and the
   20 V rail to GND both read open (or a few kΩ, not near zero). HV to GND reads high
   (the bleed resistors).
4. **No shunts fitted yet:** J14, J7-J9 and J10 are all open.

## 6. First power-up and bring-up

> ⚠️ **Read the [safety section](hardware-coin-board.md#safety-first-high-voltage) before
> powering the board.** Start with no shunts (J14 off), and work through each step below
> before adding voltage. Never skip ahead to high voltage.

The firmware's **Payphone tab** (Settings → Payphone) has three panes: **Settings**, **Log**
and **Bring-up**. The Bring-up pane walks through the steps below as a checklist and marks
each one pass or fail from the board's own readings.

**Bench test mode** (top of the Bring-up pane) is on by default: while it is on, the relay
never fires by itself, whatever coins or calls do. Leave it on until the phone is fully
tested and ready to run.

### Step 1: I²C and idle readings (no relay, no shunts)

1. **Leave J14, J7-J9 and J10 without shunts.** Don't connect the relay yet.
2. Connect the 5-wire cable to the main board's J11 (or J6 to a header).
3. Power the board from a current-limited 5 V supply. **Nothing should get warm.**
4. On the Payphone tab → Settings, turn on the Payphone features, pick the phone on the
   **Phone type** card, and tick **"A coin board is installed"**.
5. The Bring-up pane should show **U1 and U4 answering** and the 20 V rail at about
   **4.6-4.9 V** (both stages pass the 5 V through while idle), with HV a little lower.

If U1 or U4 don't answer: check the cable, especially VIO (pin 4) and GND (pin 1). I²C
works without the 5 V wire, so a reading here proves the 5 V wire is good too.

### Step 2: coin switches

Before wiring anything, try plugging the phone's coin switch cable into J3 as-is — there's
no downside, and it might just work. The board pulls each input up to VIO; closing a
switch to common (GND) reads low. Each input has its own LED on the board.

**J3 pinout and the coin switch cable:**

```
        J3 (looking at the board, pins left to right)
        pin 1       pin 2       pin 3       pin 4
        NICKEL      DIME        QUARTER     COMMON (GND)
        blue wire   red wire    white wire  green wire
          |           |           |           |
          +--- 10k ---+--- 10k ---+--- 10k ---+--- to GND
          |  pull-up   |  pull-up   |  pull-up
         to VIO       to VIO       to VIO

   Inside the phone, each coin closes its switch between
   its wire and the green common wire:

        +3.3V (VIO)              Phone's coin switches
          |                      ┌─────────────────────┐
         10k                     │   ○ nickel (blue)   │
          |                      │   ○ dime   (red)    │
   J3.1 --+---- blue wire ------│---/ ○                │
          |                      │   ○ quarter (white)  │
         LED                     │       |              │
          |                      │   ○ common (green)   │
         GND                     └───────|──────────────┘
                                         |
   J3.4 ------ green wire --------------+---- GND on board
```

Close each coin switch by hand (or drop a coin): the Bring-up pane shows it, and the board's
LED for that input blinks. The Log pane counts each coin.

**If a coin registers on the wrong input** (e.g. a nickel shows as a dime), the wires are
swapped in the plug. On the GTE / Quadrum phone, a plug forced in backwards gives a
telltale pattern: the nickel still counts but the dime and quarter don't.

**Coin switch capture** (below step 3 in the Bring-up pane) diagnoses timing: choose 2-5
coins of each kind, press Start, and drop them. It reads the inputs every 0.2 ms and shows,
for each kind, how long the switch stays closed, how the contacts bounce, and how many the
board would count. A closure under about 3 ms is "too short" (the firmware polls every 3 ms).

### Step 3: low-voltage test (J14 off, about 19 V)

1. Press **"HV on for 10 s"** in the Bring-up pane.
2. The 20 V rail should read about **20 V** and HV about **19 V**. Check both with a meter.
3. If you have a **100 Ω 5 W resistor** or a **12-24 V relay coil**, connect it across J11
   (or J2) temporarily: press Collect and Return. The board should read a firing current.
   This confirms the firing path works before you go to high voltage.

### Step 4: first high-voltage test — start low

> ⚠️ **From here on, C1 charges to dangerous voltages.** Don't touch the board, the relay
> wires, or C1's leads while HV is on. After each test, wait for D7 (the red HV LED) to go
> dark, then **measure C1 with a meter** before touching anything.

Add shunts **one at a time**, starting from the lowest voltage. Connect the coin relay now.

| Step | Shunts fitted | HV (about) | What to check |
|---|---|---|---|
| 4a | **J14 only** | **52 V** | HV on for 10 s. Read the voltage on the Bring-up pane and with a meter. The relay probably won't move yet — that's fine |
| 4b | **J14 + J9** | **60 V** | Try Collect. Watch the coin flap. If it moves all the way, stop here — this is enough voltage |
| 4c | **J14 + J8** | **78 V** | Try again if the flap didn't move at 60 V |
| 4d | **J14 + J7** | **87 V** | The GTE / Quadrum phone needs this: the levers are stiffer than the relay alone on the bench |
| 4e | Higher combos | up to **119 V** | Only if the relay still doesn't move. See the [voltage table](hardware-coin-board.md#2-connectors) for every combination |

**Always go up in voltage, never skip to the maximum.** A relay that moves at 60 V doesn't
need 119 V, and lower voltage is safer, kinder to the relay, and wastes less power.

**Drop a coin between tests** to reset a relay that switches itself off (the HD550002C's
contact opens when it operates; the next coin passing through pushes the flap back up).

### Step 5: check the polarity (Collect vs Return)

Once the relay moves, check that Collect and Return go the right way:

1. Press **Collect**: the coin flap should swing to the **coin box** side.
2. Press **Return**: the flap should swing to the **coin return** side.
3. If they're backwards, tick **"Collect and return are the wrong way round"** on the Coin
   board card (Settings pane) rather than rewiring. The firmware swaps the direction.

The Bring-up pane's current plot shows the coil current through the pulse (sampled about
every 1.7 ms) and HV beside it. You can see when the relay's own contact cuts the current
and how far C1 sagged. If the current looks like a short (very high, very fast), the board
drops FIRE early to protect itself — check the wiring.

### Step 6: full test with coins

1. Turn **Bench test mode off**.
2. Lift the handset. The board plays the "please deposit" message.
3. Drop coins. The Log pane shows each coin counted, and each collect or return with its
   reason (on answer, at hang-up, or as each coin drops, depending on the settings).
4. Make a call and hang up. Coins should be collected on answer and any overpayment returned
   at hang-up.

## 7. Troubleshooting

### If a coin isn't counted

The Bring-up pane's step 3 shows, for each coin input, the coins counted, the closures too
short to count, and the longest closure seen.

| What you see | Likely cause |
|---|---|
| Nothing on any input | The cable or a crimp. Check continuity on each wire end to end |
| Nickel works, dime and quarter don't | The J3 plug is in backwards (the GTE / Quadrum phone's plug is symmetrical enough to force in) |
| A coin shows on the wrong input | Two wires are swapped in the plug. Check which wire is which colour at J3 |
| "Too short" closures | The switch closes for under 3 ms. Try the Coin switch capture to measure it |

### If the board is flaky: check VIO and ground first

U1 and U4 need **VIO to stay above 3.0 V** with a clean ground. Measure VIO to GND at
J6 (or J1) pins 4 and 1 while the HV test runs, and compare with the main board's J11.

| What you see | Likely cause |
|---|---|
| "coin board stopped answering" then "answering" | VIO or GND open or intermittent at a crimp |
| "lost power" or "lost its settings" when K1 clicks | The supply sags: a thin or poorly crimped VIO, GND or 5 V wire |
| The EN_HV LED blinks and goes out | U1 reset, same cause |
| The 20 V rail reads about 14 V when a meter says 19-20 V | U4 is below its 2.0 V minimum; VIO is too low |
| VIO is 0 V at the coin board | A bad crimp or a pin not seated in the housing |

### If the relay doesn't move

| What you see | Likely cause |
|---|---|
| HV reads the right voltage but no current | No relay connected, or the relay cable is open. Check continuity through the coil |
| Current flows but the flap doesn't move | Not enough voltage. Go up one shunt step. The relay on the bench needs less than in the phone with its levers |
| "No current (latched down?)" on a second fire | The relay switched itself off (HD550002C). Drop a coin to reset the flap |
| HV sags to near zero instantly | A short in the relay wiring. Check J2/J11 for crossed wires |

---

**Next: [Coin Return board reference](hardware-coin-board.md)** — how the board works, every
connector and jumper, and the design details.
