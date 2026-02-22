# 🥁 Rafa Electronic Drum Machine v3.1 (2026)

The **Rafa Electronic Drum Machine** is a compact Arduino-based rhythm sequencer designed for musicians who need a simple, portable, and flexible drum companion for practice, live performance, or experimentation.

Built around an **Arduino UNO** and PCM audio playback, the device generates drum patterns and allows real-time control of instruments and tempo.

🌐 Project page:  
http://www.basshp.msxall.com

---

## 🎵 Features

- Arduino UNO based drum sequencer  
- PCM audio sample playback  
- Multiple built-in rhythm patterns  
- Adjustable tempo (30–220 BPM)  
- Real-time instrument switching  
- Instrument mute control  
- Manual foot-trigger mode  
- LED tempo indicator  
- Optional second footswitch input  
- Audio line output for amplifier or mixer  

---

## 🥁 Instruments

The drum machine includes:

- Kick  
- Tom  
- Snare  
- Clap  
- Cymbal (Hi-Hat)  
- Cowbell  

---

## 🎛 Controls

### ▶ Play / Pause Switch
Starts or stops the automatic rhythm sequencer.

### 🎚 Preset Knob
- selects rhythm patterns  
- selects instrument in manual mode  

### ⏱ BPM Knob
Adjusts tempo from **30 to 220 BPM**.

---

## 🥁 Instrument Switches (ON-OFF-ON)

Each instrument uses a **3-position ON-OFF-ON switch**:

**Top position** → Sound A  
**Center** → OFF (mute)  
**Bottom position** → Sound B  

### HiHat Switch
- Hi-Hat  
- OFF  
- Cowbell  

### Snare Switch
- Snare  
- OFF  
- Clap  

### Kick Switch
- Kick  
- OFF  
- Tom  

---

## 🦶 Manual Footswitch Mode

When **all instrument switches are in the center (OFF)**:

- the sequencer stops  
- manual mode is activated  

In manual mode:

- the footswitch triggers sounds  
- the Preset knob selects the instrument  

Available manual instruments:

Kick • Tom • Snare • Clap • Cymbal • Cowbell  

An optional second footswitch always triggers the Kick drum.

---

## 💡 LED Indicator

The LED blinks in sync with the tempo, providing a visual timing reference.

---

## 🔊 Audio Output

The device provides a line-level audio output suitable for:

- guitar amplifiers  
- mixers  
- powered speakers  
- recording interfaces  

---

## 🎯 Typical Uses

- guitar practice companion  
- live performance percussion  
- rhythm training  
- DIY electronic music setups  
- experimental sound projects  

---

## 🛠 Hardware

- Arduino UNO  
- Mini ON-OFF-ON switches  
- DPDT Play/Pause switch  
- Potentiometers (Preset & BPM)  
- Footswitch inputs  
- Audio output stage  

---

## 📦 Repository Contents

- Arduino source code  
- Wiring diagram  
- Bill of Materials (BOM)  
- Build documentation  

---

## 📜 License

Open hardware / DIY project.  
Feel free to modify and expand.

---

⭐ If you build one, share your version!


---

## 🔊 Audio Samples & Inspiration Credits

This project uses drum samples adapted from the **Arduino Korg Nano Drums** project.

Original project:
https://github.com/rkistner/arduino-korg-nano

The original samples and concept belong to their respective authors.  
Samples were converted and adapted for use with the Rafa Electronic Drum Machine.

---

## 🙏 Acknowledgements

Special thanks to the Arduino Korg Nano Drums project and the DIY Arduino community for inspiration and shared knowledge.

