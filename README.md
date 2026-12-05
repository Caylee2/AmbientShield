# AmbientShield
<img width="1072" height="863" alt="스크린샷 2026-12-05 1" src="https://github.com/user-attachments/assets/ca62013f-d7a4-4c28-a49f-0532e3598384" />
<img width="922" height="871" alt="스크린샷 2026-12-05 2" src="https://github.com/user-attachments/assets/c4c2e78b-4478-4a3e-9f6b-0969a47c4072" />

AmbientShield blocks out distracting background noise—like keyboard typing, nearby conversations, and sudden sounds—using smart ambient soundscapes.

Instead of buying expensive Active Noise Cancellation (ANC) headphones, you can use your regular earphones or speakers. AmbientShield listens to the noise level in your room and automatically turns up your custom ambient mix whenever things get loud.

---

## Why Use AmbientShield?

* **Automatic Volume Adjustment:** Keeps background sounds soft when your room is quiet, and smoothly boosts them to cover distractions the moment your environment gets noisy.
* **No Ear Pressure:** Avoids the ear fatigue and pressure caused by traditional noise-canceling headphones by masking distractions with natural sounds instead.
* **Custom Soundscapes:** Mix up to 3 sounds at once—including Rain, Brown Noise, Pink Noise, Cafe Ambience, Forest Breeze, Ocean Waves, and Campfire—or choose from ready-made presets for studying, sleeping, or working.
* **100% Private:** Your microphone audio is never recorded, saved, or sent anywhere. Sound levels are checked locally on your device every 0.1 seconds and immediately discarded.
* **Works Anywhere:** Supports 10 languages and runs right in your web browser on both desktop and mobile devices.

---

## How to Use

1. **Pick Your Sounds:** Choose up to 3 ambient sounds or select a 1-click preset combination.
2. **Start the Shield:** Click **Start Noise Shield** and allow microphone access when prompted.
3. **Adjust to Your Room:** Use the **Trigger Threshold** slider to set how sensitive it should be to room noise, and set your preferred **Base Quiet Volume**.

---

## Running Locally

To run AmbientShield on your own computer (requires a local server so your browser allows microphone access):

```bash
git clone https://github.com/your-username/ambientshield.git
cd ambientshield
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
