
# 🎨 PHOTO-ASCII

### Turn Your Photos Into Living ASCII Art!

PHOTO-ASCII is a creative Python application that transforms ordinary photographs into interactive, animated ASCII portraits.

Watch thousands of tiny characters fly into position, assemble into your image, and react dynamically to your mouse movements.

Your portrait isn't just ASCII art — it's alive!

---

## ✨ Features

- 🖼️ **Photo to ASCII:** Transform photographs into character-based portraits.
- 🌊 **Dynamic Animation:** Characters fly in and assemble into your image.
- 🖱️ **Mouse Interaction:** Characters react to cursor movements.
- 💥 **Shockwave Effect:** Left-click to create an interactive shockwave.
- 🕳️ **Black Hole Effect:** Hold right-click to pull characters toward your cursor.
- 👁️ **Automatic Blinking:** Support for eye detection and blinking.
- 🎯 **Manual Eye Selection:** Manually select eye positions.
- 📸 **Screenshot Capture:** Save your ASCII portrait as an image.
- ⚡ **Real-Time Effects:** Enjoy responsive particle animations.

---

## 🛠️ Built With

- Python 3.12+
- Pygame
- NumPy
- Pillow
- MediaPipe (Optional)

---

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/sis1105/PHOTO-ASCII.git
```

### 2. Navigate to the Project

```bash
cd PHOTO-ASCII
```

### 3. Install Dependencies

```bash
pip install pygame numpy pillow
```

### 4. Optional: Install MediaPipe

For automatic eye detection:

```bash
pip install mediapipe
```

---

## 🚀 Usage

### Run With the Default Image

```bash
python living_ascii.py
```

### Run With Your Own Photograph

```bash
python living_ascii.py path/to/your/photo.png
```

### Manually Select Your Eyes

```bash
python living_ascii.py me.png --pick-eyes
```

---

## 🎮 Controls

| Control | Action |
|---|---|
| Move Mouse | Push characters and create swirling effects |
| Left Click | Trigger shockwave |
| Hold Right Click | Create black hole effect |
| Mouse Wheel | Adjust influence radius |
| R | Replay intro animation |
| S | Save screenshot |
| H | Show/hide help text |
| ESC / Q | Quit application |

---

## 👁️ Eye Detection

PHOTO-ASCII supports multiple methods for eye detection:

1. **Saved Eye Coordinates:** Uses previously selected eye positions.
2. **MediaPipe:** Automatically detects facial landmarks.
3. **No Eye Detection:** Runs normally without blinking effects.

---

## 📂 Project Structure

```text
PHOTO-ASCII/
│
├── living_ascii.py
├── README.md
└── 1.png
```

---

## 💡 Inspiration

The idea behind PHOTO-ASCII is to bring traditional ASCII art to life through interactive animations and particle physics.

Instead of simply converting an image into text, every character becomes part of a living portrait.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

---

## ⭐ Support

If you enjoy this project, consider giving the repository a ⭐ on GitHub!

**GitHub Repository:**
https://github.com/sis1105/PHOTO-ASCII

---

<p align="center">
  Made with ❤️ and Python
</p>
