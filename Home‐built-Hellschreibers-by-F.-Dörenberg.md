The PDF titled **"Home-built Hellschreibers"** by F. Dörenberg is an exhaustive 51-page archive documenting over 20 mechanical and electronic Hellschreiber machines built by amateur radio enthusiasts since the late 1970s. Here’s a structured summary of the key content:

---

### 🧾 **Overview**

* Focuses on **homebuilt Hellschreiber printers and senders**.
* Includes original builds, construction tips, schematics, motor control circuits, audio filters, and references.

---

### 🛠️ **Key Technical Highlights**

#### 1. **Author’s Own Build (1983)**

* CNC-cut double-sided PCB structure, compact size (\~15x8x12 cm).
* Solenoid printer with tone detection, servo motor for spindle, geared motor for paper transport.
* Used **Pelikan endorsing ink** with a felt roller made from furniture pads.
* Spindle: single-thread worm, **needs 1050 rpm** to match Feld-Hell output.
* Paper transport: \~47 cm/min with 16 mm roller (\~9.3 rpm).
* **Motor speed calibration** done via:

  * Optical tachometer with IR sensor + strobe disk.
  * Measurement via oscilloscope.

#### 2. **Circuits**

* Solenoid driver and motor speed controller circuits included.
* Tips for speeding up slow relays using temporary overvoltage tricks.

#### 3. **Printer Rollers**

* Homemade from felt pads or polishing wheels.
* Ink must be **non-water-based**, to prevent rust and smearing.

---

### 🧑‍🔧 **Examples of Other Builds**

* **Mart PA0MJS**: Built 3 mechanical printers (1979–1982), including one using a bicycle dynamo.
* **DG9JO**: Used a cassette deck motor + flywheel.
* **PA0MPR & PA0ARB**: Complex diode-matrix-driven sender, no rotating drum.
* **PA3AFD**: Used threaded inserts for the spindle, cut to exactly 2 threads.
* **PA0ZR**: Complete mobile station using BPSK and slow-Hell (20 baud), self-built CPU logic with ROM fonts.
* **VK2DSH** (Australia): Combined 65C02 SBC with floppy drive parts.
* **ON4ASZ**: Used squirrel-cage AC motor for tape transport, custom rheostat for control.
* **PA0WV**: LCD-based digital version using AT90S8515 and Optrex 256x128 display.
* **PE1AQB**: Modular unit with **two** interchangeable printer heads (one needle, one spindle).
* **VE6AQO**: Optical encoder system, precision bearings, worm gears, PIC controller.
* **SQ3TCE**: Almost fully **3D-printed** unit including spindle.
* **PE1DCF**: Uses adjustable zener diode snubbers for fine magnet timing.

---

### 🎚️ **Filter Design**

* Ultra-narrow audio filter (-3 dB at 150 Hz, -60 dB at 680 Hz).
* Uses 88 mH toroidal coils (originally telephone line inductors).
* Alternatives: Toko 10RB inductors or active switched-capacitor filters (NESCAF, etc.).

---

### 📚 **Reference Sections**

* Dozens of published articles in magazines like *Electron*, *CQ-PA*, and *Funkamateur*.
* Multiple linked PDFs with schematics, filter designs, and character ROM data sheets.

---

### ✅ **Useful Links (included in the PDF)**

* [[Strobe disk generator PDF](https://www.nonstopsystems.com/radio/pdf-hell/strobe-disks.pdf)](https://www.nonstopsystems.com/radio/pdf-hell/strobe-disks.pdf)
* [[Main Hellschreiber page](https://www.nonstopsystems.com/radio/hellschreiber-homebuilt.htm)](https://www.nonstopsystems.com/radio/hellschreiber-homebuilt.htm)
* [[Filter circuits](https://www.nonstopsystems.com/radio/pdf-hell/article-hell-CW-filter.pdf)](https://www.nonstopsystems.com/radio/pdf-hell/article-hell-CW-filter.pdf)
* [[Build examples and updates](https://www.nonstopsystems.com/radio/hellschreiber-page-updates.htm)](https://www.nonstopsystems.com/radio/hellschreiber-page-updates.htm)

---

Would you like help **building one yourself**, choosing a specific circuit to reproduce, or ordering the right parts (e.g. solenoid, spindle, filters)?

#