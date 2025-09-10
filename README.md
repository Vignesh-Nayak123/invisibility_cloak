# 🧙 Invisibility Cloak using OpenCV

This project is a fun computer vision application inspired by **Harry Potter's invisibility cloak**.  
It uses **OpenCV** and **color detection** to make a cloak of a chosen color appear invisible by replacing it with the captured background.

---

## 📌 Features
- Real-time cloak invisibility effect using webcam.
- Works with any chosen color (default: **red**, but you can switch to **green** or **blue**).
- Uses HSV color space for accurate color detection.
- Noise reduction with morphological operations.

---

## 🛠️ Requirements
Make sure you have Python installed (>=3.7 recommended).  
Install the required library:
```bash
pip install opencv-python

```
🚀 How to Run

1. Clone or download this project.
2. Save the code in a file, for example: invisibility_cloak.py
3. Run the script:
```bash
python invisibility_cloak.py

```
4. The webcam will start:
  .Stay out of frame for a few seconds → this captures the background.
  .Then wear/hold your cloak (default color: red).
  .Watch the magic ✨ — the cloak will turn invisible!

5. Press q to exit.

🎨 Changing Cloak Color

By default, the project uses red cloak detection.
To change it, modify the HSV ranges in the code:
  .For Green Cloak:
```bash
lower_green = np.array([35, 40, 40])
upper_green = np.array([85, 255, 255])
mask = cv2.inRange(hsv, lower_green, upper_green)

lower_blue = np.array([94, 80, 2])
upper_blue = np.array([126, 255, 255])
mask = cv2.inRange(hsv, lower_blue, upper_blue)
```
📸 Demo
When you wear the chosen cloak color, it will be replaced by the background, making it look invisible.

⚠️ Notes
  .Ensure good lighting for better color detection.
  .Avoid wearing clothes of the same color as the cloak.
  .Works best with a single solid color cloak.
  
🧑‍💻 Author
Built with ❤️ using Python + OpenCV.

