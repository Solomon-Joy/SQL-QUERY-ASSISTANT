# SQL Query Assistant (Streamlit App)

This project is an advanced **AI-powered SQL Query Assistant** built with **Streamlit**, **Google Gemini**, **Firebase Authentication**, **MySQL/SQLite**, and **Plotly**.  
It converts plain English into SQL, executes queries, explains them, visualizes data, generates SQL learning suggestions, and more.

---

## 🚀 Features

### 🔐 Authentication (Firebase)
- Email/Password login  
- Signup  
- Email verification  
- Password reset  
- Delete account  
- Session state handling  

### 🤖 AI SQL Generator
- Convert English → SQL  
- Explanation generation  
- Expected output generation  
- Optional SQL execution  
- Text-to-speech explanation (gTTS)  

### 📂 SQL File Upload
- Upload `.sql` files  
- Auto-split multiple SQL statements  
- Execute + explain queries  

### 📊 Data Visualization (20+ chart types)
- Converts English → SQL → Data → Chart  
- Supports bar, line, scatter, pie, donut, heatmap, treemap, radar, 3D scatter, etc.  
- Download charts (PNG / SVG / PDF)  

### 🧠 Learn SQL
- Gemini extracts SQL topic  
- YouTube API fetches tutorials  

### 🗃️ Schema Explorer
- View tables, columns, and sample rows  
- Detects foreign keys  
- Graph-based schema using NetworkX + pydot  

### 📜 Query History
- Stores all executed queries  
- Export as TXT / JSON / CSV  
- Delete single entry / clear all  

---

## 🛠️ Tech Stack

- **Python 3.x**
- **Streamlit**
- **Google Gemini API**
- **Pyrebase Authentication**
- **MySQL / SQLite**
- **Plotly**
- **NetworkX**
- **SpeechRecognition & gTTS**
- **BeautifulSoup**

---

## 📁 Project Structure

```
project/
│── app.py
│── requirements.txt
│── .gitignore
│── databases/
│     └── sales_demo.db (auto-generated)
```

---

## ▶️ How to Run

### 1️⃣ Install dependencies
```
pip install -r requirements.txt
```

### 2️⃣ Add your API keys  
Open **app.py**:

```
firebase_config = { ... }
GOOGLE_API_KEY = "YOUR_API_KEY"
YOUTUBE_API_KEY = "YOUR_API_KEY"
```

### 3️⃣ Run Streamlit app
```
streamlit run app.py
```

---

## 🔧 Optional: Use Environment Variables

```
export GOOGLE_API_KEY="..."
export YOUTUBE_API_KEY="..."
export FIREBASE_API_KEY="..."
```

And update the code:

```
os.getenv("GOOGLE_API_KEY")
```

---

## 🧪 Demo Mode

A sample SQLite database (`sales_demo.db`) is auto-created with:

- customers  
- products  
- orders  

Useful for testing queries without MySQL.

---

## 📌 Requirements

Ensure you have installed:

- Python 3.9+
- Graphviz (for schema visualization)
- MySQL server (optional)

---

## 🤝 Contributing

Pull requests are welcome.

---

## 📄 License

MIT License
