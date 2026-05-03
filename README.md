# BirdTalk AI 🐦

BirdTalk is a full-stack production-ready application that classifies bird vocalizations into behavioral categories using Deep Learning (CNN).

## 🚀 Features

- **Audio Classification**: Analyze bird sounds into Alarm, Mating, Feeding, and Territorial categories.
- **Live Recording**: Record audio directly from your browser.
- **Visualizations**: Mel Spectrograms and Confidence distribution charts.
- **Admin Dashboard**: Insights into dataset distribution and system performance.
- **Modern UI**: Dark mode glassmorphism design built with React and Tailwind CSS.

## 🛠️ Tech Stack

- **Frontend**: React (Vite), Tailwind CSS, Framer Motion, Recharts.
- **Backend**: FastAPI, PyTorch, Librosa.
- **Database**: Supabase (PostgreSQL).
- **ML Model**: Custom Convolutional Neural Network (CNN).

## 📦 Installation

### Prerequisites
- Python 3.9+
- Node.js 18+
- Supabase Account

### Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Initialize the model weights:
   ```bash
   python ../scripts/initialize_model.py
   ```
4. Start the FastAPI server:
   ```bash
   uvicorn app.main:app --reload
   ```

### Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite dev server:
   ```bash
   npm run dev
   ```

## 🏃 Running the Application

To run the full-stack application, you need to open **two terminal windows**.

### Terminal 1: Backend (FastAPI)
```powershell
# From the project root
cd backend

# Fix for OpenMP error on Windows
$env:KMP_DUPLICATE_LIB_OK="TRUE"

# Run the FastAPI server
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Terminal 2: Frontend (Vite)
```powershell
# From the project root
cd frontend
# Start the development server
npm run dev
```

## 📄 Environment Variables

Copy `.env.example` to `.env` and fill in your Supabase credentials.

## 🧠 ML Model Details

The system uses a 5-layer CNN architecture optimized for 128x128 Mel Spectrograms. 
- **Input**: 1-channel Spectrogram image.
- **Output**: Softmax probabilities for 5 behavioral classes.
- **Training**: Script available in `scripts/train_model.py`.

## 🧪 Testing

To test the system, you can use sample audio files from Xeno-Canto or record your own via the 'Analyze' page.
