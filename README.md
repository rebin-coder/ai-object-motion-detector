# ai-object-motion-detector
Real-time AI Object &amp; Advanced Motion Detector running in the browser using TensorFlow.js and COCO-SSD. Features Gaussian blur noise reduction, bounding box merging, motion cooldown, and spatial awareness (Left/Center/Right). Built with a sleek dark green UI and bilingual English/Kurdish status badges.

# 🤖 AI Object & Advanced Motion Detector

A browser-based real-time computer vision web application built with **HTML, CSS, JavaScript**, **TensorFlow.js**, and the **COCO-SSD** model. It combines AI object detection with an optimized, noise-filtered motion detection engine inside a modern dark-green UI.

## ✨ Features

* **Real-Time Object Detection:** Powered by TensorFlow.js and COCO-SSD to recognize 80+ common objects directly in the browser without a backend server.
* **Advanced Motion Detection:**
  * **Gaussian Blur Filter:** Smooths frames before comparison to eliminate lighting noise and camera flicker.
  * **Grid-Based Sensitivity Control:** Adjustable slider to filter out minor movements (dust, insects, tiny shakes).
  * **Bounding Box Merging:** Combines nearby moving regions into a single clean alert box.
  * **Motion Cooldown:** Keeps the motion box visible briefly after movement stops to prevent flickering.
* **Spatial Awareness:** Automatically detects whether an object is on the **Left**, **Center**, or **Right** of the frame.
* **Bilingual Support:** Clean English bounding box labels on the canvas with Kurdish (Sorani) status badges below the video feed.
* **Custom Controls:** Live sliders for **AI Confidence Threshold** and **Motion Sensitivity**, plus Pause/Resume controls.

## 🚀 How to Run

1. Download or clone this repository.
2. Open the `index.html` file in a modern web browser (Chrome, Edge, Safari, or Firefox).
3. Click **Start (دەستپێکردن)** and grant camera permissions.
4. Adjust the **AI Confidence** and **Motion Sensitivity** sliders as needed.

> **Note:** For best camera access in browsers, run the file via a local server (e.g., VS Code Live Server) or host it using **GitHub Pages**.

## 🛠️ Technologies Used

* HTML5 & CSS3 (Dark Green UI Theme)
* Vanilla JavaScript (ES6+)
* [TensorFlow.js](https://www.tensorflow.org/js)
* [COCO-SSD Model](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd)
