# 🚲 Bike Sharing Dashboard

Dashboard interaktif untuk menganalisis data Bike Sharing menggunakan **Streamlit**.  
Dashboard ini menampilkan ringkasan metrik, pola waktu peminjaman, segmentasi pengguna, pengaruh cuaca dan musim, serta clustering permintaan.

## 📁 Struktur Folder

```
bike-sharing/
│
├── dashboard/
│   ├── dashboard.py
│   ├── day.csv
│   └── hour.csv
│
├── data/
│   ├── day.csv
│   └── hour.csv
│
├── README.md
├── notebook.ipynb
├── requirements.txt
└── url.txt
```

## Setup Environment - Anaconda
```
conda create --name bike-dashboard python=3.12
conda activate bike-dashboard
# Berali ke drive D tempat project disimpan
D:
cd bike-sharing-main
pip install -r requirements.txt
```

## Setup Environment - Shell/Terminal
```
D:
cd bike-sharing-main
pip install -r requirements.txt
```

## Run streamlit app
```
streamlit run dashboard/dashboard.py
```
