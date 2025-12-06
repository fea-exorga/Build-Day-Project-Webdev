# 🎵 SoundBoard Project

## **Project Overview**

SoundBoard is a simple web-based soundboard application built with **HTML, CSS, and JavaScript**. It allows users to play different sounds by clicking buttons. You can control volume, mute/unmute, and ensure only one sound plays at a time.

This project is perfect for learning **DOM manipulation**, **event listeners**, and working with the **HTML Audio API**.

---

## **Features**

* 9 sound buttons: Shutter, Laugh, Whistle, Clap, Pop, Dog, Cat, Lion, Eagle
* Click a button to play its sound
* Only one sound plays at a time (clicking another button stops the previous sound)
* Volume control slider
* Mute/Unmute functionality
* Responsive, simple, and user-friendly interface

---

## **How to Use**

1. Open `soundboard.html` in your browser.
2. Click any sound button to play the corresponding sound.
3. Adjust the volume using the slider.
4. Use the **Mute** button to stop all sounds or prevent them from playing.

---

## **How It Works**

* Each button is associated with an `<audio>` element via `data-sound` attribute.
* When a button is clicked:

  * All other sounds are stopped using the `stopAllSounds()` function.
  * The selected sound is played from the beginning.
* The **Mute** button toggles a boolean flag to prevent sounds from playing and stops any currently playing sound.
* Volume is controlled using the `volume` property of the audio elements.

---

## **Technologies Used**

* **HTML** – Structure of buttons, audio elements, and controls
* **CSS** – Styling, button hover effects, layout
* **JavaScript** – Event listeners, Audio API, DOM manipulation

---

## **Project Structure**

```
SoundBoard/
│
├─ soundboard.html         # Main HTML file
├─ sounds/                 # Folder containing all audio files
│   ├─ dog.mp3
│   ├─ clap.mp3
│   ├─ pop.mp3
│   ├─ laugh.mp3
│   ├─ shutter.mp3
│   ├─ cat.mp3
│   ├─ eagle.mp3
│   ├─ lion.mp3
│   └─ whistle.mp3
└─ README.md               # Project documentation
```

---

## **Learning Outcomes**

* Using the **HTML Audio API** (`play()`, `pause()`, `currentTime`, `volume`)
* Working with **DOM selectors** and `data-*` attributes
* Handling **events** with `addEventListener`
* Implementing **state control** (mute/unmute, one sound at a time)
* Styling interactive elements with CSS

---


