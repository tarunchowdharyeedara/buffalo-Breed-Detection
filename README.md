# Image-Based Breed Recognition for Cattle and Buffaloes of India

An elite, world-class static AI research portal that uses advanced computer vision and deep learning classifications to identify and map indigenous cattle and buffalo breeds of India. Developed as an academic portfolio demonstration at Narasaraopeta Engineering College.

---

## 🌟 Key Features

1. **Interactive Breed Recognition Simulator**:
   - Drag-and-drop file upload zone.
   - Device camera capture mockup.
   - Pre-loaded high-fidelity dataset sample images (Gir Cow, Murrah Buffalo, Sahiwal Cow).
   - Real-time scanning visualizer illustrating step-by-step tensor processing logs (e.g. dimensions checks, crop alignment, EfficientNetB0 forward runs).
   - Results dashboard rendering scientific classifications, lactational yields, adaptable weight thresholds, disease resistances, and highlighted origin territories.
   
2. **Stylized India Origin Map**:
   - Custom-designed, lightweight interactive SVG India Map.
   - Highlight animations triggered dynamically by script variables during breed classifications.

3. **Breed Database browser**:
   - Structured JSON database housing detailed profiles for 28 indigenous breeds (18 Cattle, 10 Buffalo).
   - Category species filtering tabs (All, Cattle, Buffalo).
   - Live query searches mapping names, native regions, and purpose filters.
   - Multi-page pagination controls.
   - Modal popup windows detailing characterizations.

4. **Dynamic Canvas Charting Engine**:
   - Lightweight custom canvas charts drawn from pure Javascript (No Chart.js/D3 dependencies).
   - Interactive bar chart displaying dataset parameters.
   - Live simulated line chart illustrating hyperparameter training trajectories.

5. **AI Architecture & Training Panels**:
   - Interactive model node inspector revealing spatial layer mechanics on hover (MBConv layers, Squeeze-and-Excitation attention).
   - Hyperparameter optimizer simulator enabling adjustment of optimizer algorithms (Adam, SGD), learning rates, batch sizes, and epochs to watch loss decay curves plot in real time.

6. **Full Responsive Design**:
   - Mobile-first flexible layouts with custom glassmorphic accents, backdrop-blur borders, custom typography (Inter, Poppins), and light/dark theme variables.

---

## 🛠️ Technological Constraints & Stack

- **Frameworks Used**: None.
- **Dependencies**: None. No Node.js, npm package managers, Tailwind build steps, Webpack compilation, or server frameworks.
- **Languages**: 
  - **HTML5**: Semantic layout hierarchy.
  - **CSS3**: Variable configurations, CSS Grid & Flexbox, scrollbar configurations, keyframe animations, dark/light theme tokens.
  - **Vanilla ES6 JS**: Canvas-based particle backgrounds, custom chart plotting algorithms, filters, timelines, and print triggers.

---

## 📁 File Structure

```text
breed detecter/
├── index.html        # Main HTML structural hub containing inline SVGs
├── style.css         # Responsive styling sheet & Light/Dark design systems
├── script.js         # Core interactive logic, charting engine, & database
├── README.md         # Project documentation (this file)
└── images/           # Contains generated dataset sample files
    ├── gir_cow.png
    ├── murrah_buffalo.png
    └── sahiwal_cow.png
```

---

## 🚀 Execution & Deployment Instructions

### Run Locally
To run the website locally:
1. Clone or download this directory to your machine.
2. Double-click the `index.html` file in any browser (Google Chrome, Microsoft Edge, Mozilla Firefox, Safari).
3. No local server, npm configurations, or installations are required.

### Publish on GitHub Pages
To publish and host this website online:
1. Create a new public repository on [GitHub](https://github.com).
2. Upload all the directory files (including `index.html`, `style.css`, `script.js`, and `images/`) directly to the root of the repository.
3. Navigate to **Settings** > **Pages** inside your repository dashboard.
4. Select the `main` or `master` branch under the **Build and deployment** section, and click **Save**.
5. Your world-class AI research website will be hosted live on `https://<your-username>.github.io/<repo-name>/` in less than a minute.

---

## 👥 Research & Development Team
- **E Tarun Chowdary** (Lead Developer, CSE Dept.)
- **V Prudvi** (Machine Learning Specialist, CSE Dept.)
- **M Anand** (UI/UX Architect, CSE Dept.)
- **Narasaraopeta Engineering College** (Institution partner)
