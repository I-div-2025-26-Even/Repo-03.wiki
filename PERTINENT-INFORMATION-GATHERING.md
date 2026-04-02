# 2. Pertinent Information Gathering – Poojari Bot

## 📌 Project Overview
The **Poojari Bot** is a robotic system designed to automate the traditional Hindu ritual of *Aarti*.  
It integrates **mechanical systems, embedded electronics, and programming** to replicate human actions such as rotating the aarti plate, ringing bells, and playing devotional music.

---

## 🔍 Background Research

### 🤖 Robotics in Religious Practices
- Robots have already been used to perform aarti using robotic arms that move lamps in circular motion.
- These systems replicate human ritual gestures with programmed precision.

🔗 Source:  
- https://asiatimes.com/2023/03/robots-are-performing-hindu-rituals/ :contentReference[oaicite:0]{index=0}  
- https://madrascourier.com/insight/robots-are-performing-hindu-rituals-will-robots-replace-priests/ :contentReference[oaicite:1]{index=1}  

---

### 🏗️ Existing Aarti Robot Implementations
- Robots developed in India can:
  - Perform aarti automatically
  - Ring bells and play traditional instruments
  - Be controlled via microcontrollers like ATmega8

🔗 Source:  
- https://www.punekarnews.in/a-robot-that-performs-aarti-pune-schoolboy-designs-robot-for-safe-and-healthy-ganeshotsav/ :contentReference[oaicite:2]{index=2}  

---

### ⚙️ Mechanical Mechanisms Used
Typical mechanisms involved in Aarti machines:

- **Rotating Disc Mechanism** → Circular motion for aarti plate  
- **Cam and Follower Mechanism** → Controlled repetitive motion  
- **Gear Systems (Spur Gears)** → Speed and torque control  
- **Spring Mechanism** → Return motion  
- **Motor-driven Shafts** → Continuous rotation  

🔗 Source:  
- https://ijarsct.co.in/Paper23674.pdf :contentReference[oaicite:3]{index=3}  

---

### 🔌 Control Systems & Electronics
- Microcontrollers (e.g., ATmega8, Arduino)
- Motor drivers for controlling rotation
- Sensors for automation (optional)
- Embedded C / C++ programming

Example:
- Robots use closed-loop feedback systems for high accuracy (~98%)

🔗 Source:  
- https://www.newindianexpress.com/states/kerala/2019/Apr/28/this-robot-performs-aarti-and-puja-even-after-32-years-1970272.html :contentReference[oaicite:4]{index=4}  

---

### 🔊 Additional Features in Advanced Systems
- Automatic bell ringing
- Playing devotional music (speaker integration)
- One-touch operation
- Multi-function ritual execution

🔗 Source:  
- https://www.pakkoamdavadi.in/products/fully-automatic-aarati-machine :contentReference[oaicite:5]{index=5}  

---

## 🧠 Key Insights (Don’t Ignore This)
- Automation improves **consistency and precision** in rituals  
- Reduces **human effort and fatigue**  
- Useful for:
  - Elderly or physically challenged users  
  - Large-scale temple automation  

But:
- Raises questions about **authenticity and human involvement in rituals**

---

## ⚙️ Possible System Design for Poojari Bot

### 🔩 Mechanical Subsystems
- Rotating Aarti Plate (Motor + Gear)
- Bell Mechanism (Cam-based or Solenoid)
- Flower Shower Mechanism (Servo-controlled)

### 🔌 Electronics
- Microcontroller (Arduino / ATmega)
- Motor Driver (L298N)
- Power Supply Unit

### 💻 Software
- Embedded C / Arduino Code
- Predefined Aarti motion sequences
- Timer-based automation

---

## 🚀 Future Improvements
- Voice-controlled Aarti (AI integration)
- Mobile app control
- Vision-based idol detection
- Fully autonomous ritual sequencing

---

## 📚 Conclusion
The Poojari Bot is a fusion of **tradition and engineering**, combining:
- Mechanical design  
- Embedded systems  
- Automation  

It represents how robotics can be applied beyond industrial use into **cultural and religious domains**.