# 🎥 QueryTube – Semantic Search on YouTube Data

**QueryTube** is an AI-powered web application that performs **semantic video search** on YouTube data.  
Unlike traditional keyword searches, QueryTube understands the *meaning* behind user queries and retrieves the most contextually relevant YouTube videos using **vector similarity search**.

---

## 🚀 Features

- 🔍 **Semantic Search:** Finds videos based on meaning, not just keywords.  
- 📹 **Video Metadata + Transcript Integration:** Uses both video descriptions and transcripts for better context.  
- 💾 **CSV-based Storage:** All intermediate and cleaned datasets are stored as CSV files for transparency and simplicity.  
- 🧠 **Vector Embeddings (ChromaDB):** Efficiently stores and retrieves text embeddings for similarity matching.  
- 🌐 **Interactive Web UI:** Built with Bootstrap for responsive video search and display.  
- ⚙️ **Python Backend:** Flask and FastAPI handle embedding generation and search APIs.

---

## 🧩 Tech Stack

| Layer | Technology | Purpose |
|-------|-------------|----------|
| **Frontend** | **HTML, CSS (Bootstrap 5), JavaScript** | Builds a clean, responsive interface where users input search queries and view semantically matched YouTube videos. |
| **Backend** | **Python (Flask / FastAPI)** | Manages the search API, embedding generation, and ChromaDB-based similarity search logic. |
| **Data Storage** | **CSV Files** | Stores intermediate and cleaned datasets such as metadata, transcripts, and processed outputs before embedding. |
| **Vector Database** | **ChromaDB** | Stores and retrieves video embeddings for semantic similarity search. |
| **ML Models** | **Sentence Transformers / OpenAI Embeddings** | Converts video metadata and transcripts into dense vector embeddings to understand semantic meaning. |
| **Version Control** | **Git + GitHub** | Used for source control, collaboration, and version management of the project. |

---

## 🔄 Sequential Pipeline Overview

QueryTube’s data flow follows a **six-stage pipeline** — from YouTube data collection to semantic video search.

---

### **1️⃣ YouTube Video Metadata Collection**
📜 **Script:** `Python modules/Yt_video_data_collection_task_1.py`  
🧠 **Description:**  
- Uses the **YouTube Data API** to collect metadata for 50–70 long-form videos (non-Shorts) from a selected channel.  
- Filters out short videos and gathers detailed channel info.  
- Saves the data as a merged CSV.  
- Loads API key securely from `.env`.  

📦 **Key Output:**  
`YT_DataCollection_Task_1.csv`

---

### **2️⃣ Transcript Extraction**
📜 **Script:** `Python modules/transcripts.py`  
🧠 **Description:**  
- Extracts transcripts for each video using the YouTube Transcript API.  
- Implements retry logic, proxy handling, and resume functionality.  

📦 **Key Output:**  
`Output/all_transcripts.csv`

---

### **3️⃣ Data Cleaning & Processing**
📜 **Scripts:**  
- `EDA_and_Data_Quality_check_task_1.py` – for **video metadata**  
- `EDA_and_Data_Quality_Check_Task_2_Dataset.py` – for **transcripts**

🧠 **Description:**  
- Cleans and validates datasets.  
- Removes duplicates, fills missing values, and adds key NLP/statistical columns.  
- Produces cleaned outputs and summary reports.

📦 **Outputs:**  
`Cleaned_Metadata.csv`, `Cleaned_Transcripts.csv`

---

### **4️⃣ Exploratory Data Analysis (EDA) & Data Quality Reporting**
📊 **Description:**  
- Automatically generates data quality reports and visualizations.  
- Analyzes distributions, missing data, token lengths, and keyword frequencies.  
- Outputs plots and summary reports for validation.

📦 **Outputs:**  
Stored in `/reports` or `/output` folders as `.png`, `.html`, or `.csv`.

---

### **5️⃣ Embeddings & Vector Database (ChromaDB)**
📜 **Script:** `chromastoring.py`  
🧠 **Description:**  
- Converts cleaned transcripts and metadata into **semantic embeddings** using Sentence Transformers or OpenAI Embeddings API.  
- Stores them in **ChromaDB** for efficient semantic retrieval.  
- Enables **cosine similarity** search for query matching.

📦 **Key Output:**  
Vector database collection (`youtube_data`)

---

### **6️⃣ Semantic Search API & Web UI**
📜 **Backends:**  
- Flask app → `ai_app.py`  
- FastAPI service → `api.py`  

📜 **Core Logic:** `Search_Query_main.py` (handles embedding-based search)

🎨 **Frontend:**  
`frontend/index1.html` provides a clean, user-friendly interface for entering text queries and viewing top-matched videos.

🧠 **Description:**  
- User query → converted to embedding → ChromaDB search → returns ranked results.  
- Displays YouTube video links, titles, and descriptions side-by-side.

---

### ⚙️ **End-to-End Flow Summary**
YouTube Data API → Metadata CSV  
        ↓  
Transcript Extraction → Transcripts CSV  
        ↓  
Data Cleaning / EDA → Cleaned & Validated Datasets  
        ↓  
Embedding Generation → ChromaDB Vector Store  
        ↓  
Semantic Search API + Frontend → Interactive QueryTube UI

