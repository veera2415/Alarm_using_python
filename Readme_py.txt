

# ⏰ Alarm Clock (Python Mini Project)

This is a simple **Python-based Alarm Clock** that lets you set a specific time in `HH:MM` format and alerts you when it’s time to wake up.

---

## 🚀 Features

* Takes user input for alarm time (`HH:MM` format).
* Continuously checks the current system time every second.
* Notifies you when the time matches your alarm.
* Lightweight and easy to understand — perfect for beginners learning Python basics.

---

## 🧠 How It Works

1. The program uses the **`time`** module to get the current system time.
2. It compares the current time with the user-input alarm time.
3. Once the times match, it prints **"Time to wake up!"**.

---

## 📝 Code Overview

```python
import time

print(time.strftime("%H:%M"))
alarm_time = input("Enter the alarm time (HH:MM): ")
while time.strftime("%H:%M") != alarm_time:
    time.sleep(1)
print("Time to wake up!")
```

---

## ⚙️ Requirements

* Python 3.x
* No external libraries required (uses built-in `time` module)

---

## ▶️ How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/alarm-clock-python.git
   ```
2. Navigate to the project directory:

   ```bash
   cd alarm-clock-python
   ```
3. Run the script:

   ```bash
   python alarm.py
   ```
4. Enter the alarm time in `HH:MM` format (24-hour format).
5. Wait for the alert message!

---

## 💡 Future Enhancements

* Add sound notifications when the alarm goes off.
* Add GUI using **Tkinter** or **PyQt**.
* Allow multiple alarms or recurring alarms.

---


