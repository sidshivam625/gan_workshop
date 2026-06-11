# 🎓 Beginner-Friendly Workshop: StyleGAN3 Web App

**Perfect for workshops, teaching, and quick demos!**

This guide shows you how to export your Colab notebook StyleGAN3 functionality into a simple web page with **zero complexity** - just basic HTML, CSS, and Python.

---

## 🎯 What You'll Build

A simple web page where users can:
- Enter a seed number
- Click "Generate" button
- See a generated shoe image
- Download the image

**No frameworks, no databases, no deployment complexity!**

---

## 📁 Project Structure (Super Simple!)

```
stylegan3-simple/
├── backend/
│   ├── app.py              # Simple Flask server (50 lines!)
│   ├── generator.py        # StyleGAN3 wrapper (30 lines!)
│   └── requirements.txt    # Dependencies
├── frontend/
│   ├── index.html          # Single page (100 lines!)
│   ├── style.css           # Styling (50 lines!)
│   └── script.js           # JavaScript (80 lines!)
└── models/
    └── network-snapshot-000770.pkl  # Your model
```

**Total code: ~300 lines! Perfect for teaching.**

---

## 🚀 Step 1: Export Code from Colab

### A. Save Your Model

```python
# In your Colab notebook, save the model
import pickle
from google.colab import files

# Save model
with open('stylegan3_model.pkl', 'wb') as f:
    pickle.dump({'G_ema': G}, f)

# Download to your computer
files.download('stylegan3_model.pkl')
```

### B. Extract Core Functions

Create `generator.py` from your notebook functions:

```python
# generator.py - Simple wrapper for StyleGAN3
import torch
import numpy as np
import pickle
from PIL import Image

class SimpleGenerator:
    def __init__(self, model_path, device='cpu'):
        print("Loading model...")
        with open(model_path, 'rb') as f:
            self.G = pickle.load(f)['G_ema'].to(device).eval()
        self.device = device
        print("✓ Model loaded!")
    
    def generate(self, seed, truncation=0.7):
        """Generate image from seed - Simple!"""
        # Generate latent code
        z = np.random.RandomState(seed).randn(1, self.G.z_dim)
        z = torch.from_numpy(z).float().to(self.device)
        
        # Generate image
        with torch.no_grad():
            w = self.G.mapping(z, None, truncation_psi=truncation)
            img = self.G.synthesis(w)
            
            # Convert to PIL Image
            img = (img.permute(0, 2, 3, 1) * 127.5 + 128).clamp(0, 255).to(torch.uint8)
            img = img[0].cpu().numpy()
            
        return Image.fromarray(img)

# Test it!
if __name__ == "__main__":
    gen = SimpleGenerator('models/network-snapshot-000770.pkl')
    img = gen.generate(seed=42)
    img.save('test.png')
    print("✓ Test image saved!")
```

---

## 🔧 Step 2: Create Simple Backend

### `app.py` - Flask Server (Super Simple!)

```python
from flask import Flask, request, jsonify, send_file
from flask_cors import CORS
from generator import SimpleGenerator
import io
import base64

app = Flask(__name__)
CORS(app)  # Allow requests from frontend

# Load model once when server starts
print("Starting server...")
generator = SimpleGenerator('models/network-snapshot-000770.pkl', device='cpu')
print("✓ Server ready!")

@app.route('/')
def home():
    return "StyleGAN3 API is running!"

@app.route('/generate', methods=['POST'])
def generate():
    """Generate image from seed"""
    data = request.json
    seed = data.get('seed', 42)
    truncation = data.get('truncation', 0.7)
    
    print(f"Generating image with seed={seed}, truncation={truncation}")
    
    # Generate image
    img = generator.generate(seed, truncation)
    
    # Convert to base64 for sending to frontend
    buffered = io.BytesIO()
    img.save(buffered, format="PNG")
    img_base64 = base64.b64encode(buffered.getvalue()).decode()
    
    return jsonify({
        'success': True,
        'image': f'data:image/png;base64,{img_base64}',
        'seed': seed
    })

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
```

### `requirements.txt`

```
flask==3.0.0
flask-cors==4.0.0
torch==2.0.0
Pillow==10.0.0
numpy==1.24.0
```

---

## 🎨 Step 3: Create Simple Frontend

### `index.html` - Single Page App

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleGAN3 Shoe Generator - Workshop Demo</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <!-- Header -->
        <header>
            <h1>👟 AI Shoe Generator</h1>
            <p>Generate unique shoe designs with AI!</p>
        </header>

        <!-- Controls -->
        <div class="controls">
            <div class="input-group">
                <label for="seed">Seed (0-10000):</label>
                <input type="number" id="seed" value="42" min="0" max="10000">
                <button onclick="randomSeed()" class="btn-secondary">🎲 Random</button>
            </div>

            <div class="input-group">
                <label for="truncation">Quality (0.3-1.5):</label>
                <input type="range" id="truncation" min="0.3" max="1.5" step="0.1" value="0.7">
                <span id="truncation-value">0.7</span>
            </div>

            <button onclick="generateImage()" id="generate-btn" class="btn-primary">
                🎨 Generate Image
            </button>
        </div>

        <!-- Image Display -->
        <div class="image-container">
            <div id="loading" class="loading" style="display: none;">
                <div class="spinner"></div>
                <p>Generating your shoe...</p>
            </div>
            
            <img id="generated-image" src="" alt="Generated shoe will appear here" style="display: none;">
            
            <div id="placeholder" class="placeholder">
                <p>👆 Enter a seed and click "Generate Image" to start!</p>
            </div>
        </div>

        <!-- Info -->
        <div class="info">
            <p id="seed-info">Current seed: 42</p>
            <button onclick="downloadImage()" id="download-btn" style="display: none;" class="btn-secondary">
                💾 Download Image
            </button>
        </div>

        <!-- Instructions -->
        <div class="instructions">
            <h3>🎓 How to Use:</h3>
            <ol>
                <li>Enter a seed number (each number creates a unique shoe)</li>
                <li>Adjust the quality slider (lower = more realistic)</li>
                <li>Click "Generate Image" and wait ~5 seconds</li>
                <li>Try different seeds to explore designs!</li>
            </ol>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>
```

### `style.css` - Simple & Clean

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
}

.container {
    max-width: 800px;
    margin: 0 auto;
    background: white;
    border-radius: 20px;
    padding: 40px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.3);
}

header {
    text-align: center;
    margin-bottom: 30px;
}

h1 {
    color: #333;
    margin-bottom: 10px;
}

header p {
    color: #666;
    font-size: 18px;
}

.controls {
    background: #f8f9fa;
    padding: 25px;
    border-radius: 10px;
    margin-bottom: 30px;
}

.input-group {
    margin-bottom: 20px;
}

.input-group label {
    display: block;
    margin-bottom: 8px;
    font-weight: 600;
    color: #333;
}

input[type="number"],
input[type="range"] {
    width: 60%;
    padding: 10px;
    border: 2px solid #ddd;
    border-radius: 5px;
    font-size: 16px;
    margin-right: 10px;
}

input[type="range"] {
    width: 70%;
}

#truncation-value {
    font-weight: bold;
    color: #667eea;
}

button {
    padding: 12px 24px;
    border: none;
    border-radius: 5px;
    font-size: 16px;
    cursor: pointer;
    transition: all 0.3s;
}

.btn-primary {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    width: 100%;
    font-size: 18px;
    font-weight: bold;
}

.btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
}

.btn-primary:disabled {
    background: #ccc;
    cursor: not-allowed;
    transform: none;
}

.btn-secondary {
    background: #28a745;
    color: white;
}

.btn-secondary:hover {
    background: #218838;
}

.image-container {
    min-height: 400px;
    background: #f8f9fa;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 20px;
    position: relative;
    overflow: hidden;
}

#generated-image {
    max-width: 100%;
    height: auto;
    border-radius: 10px;
}

.placeholder {
    text-align: center;
    color: #999;
    font-size: 18px;
}

.loading {
    text-align: center;
}

.spinner {
    border: 4px solid #f3f3f3;
    border-top: 4px solid #667eea;
    border-radius: 50%;
    width: 50px;
    height: 50px;
    animation: spin 1s linear infinite;
    margin: 0 auto 20px;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}

.info {
    text-align: center;
    margin-bottom: 20px;
}

#seed-info {
    font-size: 16px;
    color: #666;
    margin-bottom: 10px;
}

.instructions {
    background: #e3f2fd;
    padding: 20px;
    border-radius: 10px;
    border-left: 4px solid #2196f3;
}

.instructions h3 {
    color: #1976d2;
    margin-bottom: 15px;
}

.instructions ol {
    margin-left: 20px;
}

.instructions li {
    margin-bottom: 8px;
    color: #555;
}
```

### `script.js` - Simple JavaScript

```javascript
// Configuration
const API_URL = 'http://localhost:5000';

// Update truncation value display
document.getElementById('truncation').addEventListener('input', (e) => {
    document.getElementById('truncation-value').textContent = e.target.value;
});

// Random seed generator
function randomSeed() {
    const seed = Math.floor(Math.random() * 10000);
    document.getElementById('seed').value = seed;
}

// Generate image
async function generateImage() {
    const seed = parseInt(document.getElementById('seed').value);
    const truncation = parseFloat(document.getElementById('truncation').value);
    
    // Validation
    if (isNaN(seed) || seed < 0 || seed > 10000) {
        alert('Please enter a valid seed between 0 and 10000');
        return;
    }
    
    // Show loading
    showLoading();
    
    try {
        // Call API
        const response = await fetch(`${API_URL}/generate`, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({ seed, truncation })
        });
        
        if (!response.ok) {
            throw new Error('Generation failed');
        }
        
        const data = await response.json();
        
        // Display image
        displayImage(data.image, data.seed);
        
    } catch (error) {
        console.error('Error:', error);
        alert('Failed to generate image. Make sure the backend server is running!');
        hideLoading();
    }
}

// Show loading state
function showLoading() {
    document.getElementById('loading').style.display = 'block';
    document.getElementById('placeholder').style.display = 'none';
    document.getElementById('generated-image').style.display = 'none';
    document.getElementById('download-btn').style.display = 'none';
    document.getElementById('generate-btn').disabled = true;
}

// Hide loading state
function hideLoading() {
    document.getElementById('loading').style.display = 'none';
    document.getElementById('generate-btn').disabled = false;
}

// Display generated image
function displayImage(imageData, seed) {
    hideLoading();
    
    const img = document.getElementById('generated-image');
    img.src = imageData;
    img.style.display = 'block';
    
    document.getElementById('seed-info').textContent = `Generated with seed: ${seed}`;
    document.getElementById('download-btn').style.display = 'inline-block';
}

// Download image
function downloadImage() {
    const img = document.getElementById('generated-image');
    const seed = document.getElementById('seed').value;
    
    // Create download link
    const link = document.createElement('a');
    link.href = img.src;
    link.download = `shoe_seed_${seed}.png`;
    link.click();
}

// Generate on Enter key
document.getElementById('seed').addEventListener('keypress', (e) => {
    if (e.key === 'Enter') {
        generateImage();
    }
});
```

---

## 🏃 Step 4: Run Your Web App

### Option A: Run Locally (Easiest)

1. **Install Python dependencies:**
```bash
cd backend
pip install -r requirements.txt
```

2. **Start the backend server:**
```bash
python app.py
```
You should see: `✓ Server ready!`

3. **Open the frontend:**
- Simply open `frontend/index.html` in your browser
- Or use Python's simple HTTP server:
```bash
cd frontend
python -m http.server 8000
```
Then visit: `http://localhost:8000`

4. **Try it out!**
- Enter seed: 42
- Click "Generate Image"
- Wait 5-10 seconds
- See your AI-generated shoe!

### Option B: Deploy on Colab (For Workshops)

If you want to run this **directly in Colab** for a workshop:

```python
# In Colab notebook
!pip install flask flask-cors pyngrok

# Start Flask in background
from flask import Flask, request, jsonify
from flask_cors import CORS
import threading
from pyngrok import ngrok

app = Flask(__name__)
CORS(app)

@app.route('/generate', methods=['POST'])
def generate():
    data = request.json
    seed = data.get('seed', 42)
    truncation = data.get('truncation', 0.7)
    
    # Use your existing generation code
    z = generate_latent(seed, device)
    img = generate_image(G, z, truncation_psi=truncation)
    
    # Convert to base64
    import io
    import base64
    from PIL import Image
    
    buffered = io.BytesIO()
    Image.fromarray(img).save(buffered, format="PNG")
    img_base64 = base64.b64encode(buffered.getvalue()).decode()
    
    return jsonify({
        'success': True,
        'image': f'data:image/png;base64,{img_base64}',
        'seed': seed
    })

# Start server in background
threading.Thread(target=lambda: app.run(host='0.0.0.0', port=5000)).start()

# Create public URL with ngrok
public_url = ngrok.connect(5000)
print(f"✓ Public API URL: {public_url}")
print(f"Update API_URL in script.js to: {public_url}")
```

---

## 🎓 Workshop Teaching Guide

### **Part 1: Understanding the Architecture (10 min)**

Show this diagram on a whiteboard:
```
[Browser]  ←→  [Python Server]  ←→  [StyleGAN3 Model]
  HTML           Flask                 Neural Network
   ↓              ↓                         ↓
User clicks → Sends seed → Generates image
   ←           ←               ←
Displays    Sends back     Returns pixels
 image      base64 data
```

### **Part 2: Code Walkthrough (20 min)**

1. **Show `index.html`**: "This is what users see"
2. **Show `script.js`**: "This handles button clicks and calls the API"
3. **Show `app.py`**: "This receives requests and generates images"
4. **Show `generator.py`**: "This is your Colab code wrapped up"

### **Part 3: Hands-On (30 min)**

Let students:
1. Change the seed numbers
2. Modify the HTML (change colors, text)
3. Add a new slider (challenge: add a "style slider")
4. Try different truncation values

### **Part 4: Extensions (Optional)**

Challenge students to add:
- [ ] History of generated images
- [ ] Multiple image generation
- [ ] Share button (copy seed to clipboard)
- [ ] Preset seed buttons (favorites)

---

## 🎯 Common Issues & Solutions

### Issue 1: "Cannot connect to server"
**Solution**: Make sure Flask is running on port 5000
```bash
python app.py
# Should see: "Running on http://0.0.0.0:5000"
```

### Issue 2: "CORS error"
**Solution**: Make sure `flask-cors` is installed
```bash
pip install flask-cors
```

### Issue 3: "Model not found"
**Solution**: Check model path in `generator.py`
```python
# Make sure path is correct
generator = SimpleGenerator('models/your-model.pkl')
```

### Issue 4: "Out of memory"
**Solution**: Use CPU instead of GPU for small demos
```python
device = 'cpu'  # Change from 'cuda'
```

---

## 📦 Complete Workshop Package

Create a zip file for students with:
```
workshop-package.zip
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── backend/
│   ├── app.py
│   ├── generator.py
│   └── requirements.txt
├── README.md (this guide)
└── slides.pdf (optional presentation)
```

---

## 🚀 Next Steps

After mastering this basic version, students can:

1. **Add More Features**
   - Multiple sliders for style control
   - Image gallery
   - Video generation
   - Style mixing

2. **Deploy Online**
   - Frontend: GitHub Pages (free!)
   - Backend: Render.com (free tier)
   - Full guide: See `ARCHITECTURE_PLAN.md`

3. **Learn Frameworks**
   - React for frontend
   - FastAPI for backend
   - Database integration

---

## 📚 Learning Resources

- **HTML/CSS/JS**: [MDN Web Docs](https://developer.mozilla.org/)
- **Flask**: [Flask Tutorial](https://flask.palletsprojects.com/)
- **StyleGAN3**: [NVIDIA GitHub](https://github.com/NVlabs/stylegan3)

---

## 💡 Tips for Teaching

1. **Start Simple**: Show the basic version first
2. **Live Coding**: Modify code together in real-time
3. **Encourage Experimentation**: Let them break things!
4. **Pair Programming**: Students help each other
5. **Show Results**: Display everyone's generated images

---

## ✅ Checklist for Workshop Day

**Before Workshop:**
- [ ] Test everything works on your machine
- [ ] Prepare sample seeds with good results
- [ ] Have backup plan (screenshots) if live demo fails
- [ ] Print handouts with code snippets

**During Workshop:**
- [ ] Show working demo first
- [ ] Explain architecture diagram
- [ ] Code walkthrough
- [ ] Hands-on time
- [ ] Troubleshoot common issues

**After Workshop:**
- [ ] Share GitHub repository
- [ ] Collect feedback
- [ ] Share extension challenges

---

**Perfect for:**
- 🎓 University workshops
- 👥 Hackathons
- 🏢 Company training
- 🎨 Art & tech collaborations
- 📚 Self-learning

**Time Required:**
- Setup: 15 minutes
- Workshop: 1-2 hours
- Extensions: Unlimited!

---

**Last Updated**: January 20, 2026  
**Difficulty**: Beginner-Friendly ⭐⭐☆☆☆  
**Prerequisites**: Basic HTML, Python knowledge  
**Workshop Ready**: ✅ Yes!
