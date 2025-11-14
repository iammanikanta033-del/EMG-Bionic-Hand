# EMG-Based Bionic Hand (Prosthetic Robotic Hand)


The system reads EMG signals from the user’s forearm muscles and converts them into intuitive hand gestures using an Arduino-based embedded system and Shape-Memory Alloy (SMA) actuators.

---

## 🚀 Features

- **Lightweight 3D-printed prosthetic hand**
- **Gesture control using EMG signals**
- **Arduino UNO–based embedded control**
- **SMA actuator system for finger & thumb motion**
- **Real-time signal processing (rectification, smoothing, thresholding)**

---

## 🛠 Hardware Used

- Arduino UNO  
- EMG sensor module (MyoWare / AD8226-based)
- Instrumentation amplifier
- SMA wire (0.5 mm) for actuation  
- 3D-printed hand frame  
- Electrodes for EMG detection  
- Dual power supply (+Vs, –Vs)

---

## 📡 System Workflow

1. EMG electrodes capture muscle activity  
2. Instrumentation amplifier boosts signal  
3. Arduino performs filtering and threshold analysis  
4. Gesture detected → mapped to actuator control  
5. SMA wires heat + contract to move fingers  

---

## 🧪 Signal Processing Pipeline

- Full-wave rectification  
- Moving average smoothing  
- Adaptive threshold detection  
- Gesture classification (open, close, thumb, custom)


---

## 🖐 3D Printed Mechanical Hand


