# Pemrograman-Web-IoT-Energi-Terbarukan
Renewable Energy IoT Web Programming

# ⚡ Pemrograman Web: IoT & Energi Terbarukan

<div align="center">

![](📸_media/banner.png)

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-yellow?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![React](https://img.shields.io/badge/React-18%2B-blue?logo=react&logoColor=white)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-green?logo=node.js&logoColor=white)](https://nodejs.org/)
[![MQTT](https://img.shields.io/badge/MQTT-IoT-lightgrey?logo=data:image/svg+xml;base64,PHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PHBhdGggZD0iTTEyIDJjNS41MyAwIDEwIDQuNDcgMTAgMTBzLTQuNDcgMTAtMTAgMTAtMTAtNC40Ny0xMC0xMCA0LjQ3LTEwIDEwLTEwem0wIDhjMi43NiAwIDUgMi4yNCA1IDVzLTIuMjQgNS01IDUtNS0yLjI0LTUtNSAyLjI0LTUgNS01em0wIDhjLTIuNzYgMC01LTIuMjQtNS01czIuMjQtNSA1LTUgNSA1IDUgNS0yLjI0IDUtNSg1em0wLTExYy0uNTUgMC0xIC40NS0xIDEgMCAuNTUuNDUgMSAxIDEgMSAuNTUgMCIDEgLjQ1IDEtMXMtLjQ1LTEtMS0xeiIgZmlsbD0iI0ZGMjQyRCIvPjwvc3ZnPg==)](https://mqtt.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Ongoing-success.svg)]()

**📚 Dokumentasi lengkap perjalanan belajar 16 minggu mata kuliah "Pemrograman Website" dengan fokus studi kasus: Dashboard Kontrol IoT, Visualisasi Big Data, dan Manajemen Energi Terbarukan.**

[SYLLABUS.md](SYLLABUS.md) • [🚀 Quick Start](#-quick-start) • [📊 Progres Belajar](#-progres-belajar-16-minggu) • [💡 Daftar Proyek (64 Proyek Mini)](#-64-proyek-mini)

</div>

---

## 🎯 Tentang Repositori Ini

Selamat datang! Repositori ini adalah jurnal belajar publik saya untuk mata kuliah **Pemrograman Website**.

Berbeda dari pemrograman web pada umumnya yang berfokus pada e-commerce atau aplikasi CRUD, mata kuliah ini akan mengeksplorasi persimpangan antara **Web Frontend**, **Hardware (IoT/Mikrokontroller)**, **Data Science (ML/Big Data)**, dan **Teknik Elektro (Energi Terbarukan)**.

Tujuannya adalah untuk membangun aplikasi web fungsional yang dapat:
* **Memantau** sensor IoT (suhu, voltase, arus) secara *real-time*.
* **Memvisualisasikan** data historis (Big Data) dari sistem energi.
* **Mengintegrasikan** model Machine Learning (misalnya, untuk prediksi beban atau *predictive maintenance*).
* **Mengontrol** aktuator/perangkat (misalnya, menyalakan/mematikan panel surya) melalui antarmuka web.

---

## 📚 Konten Mata Kuliah

Perjalanan 16 minggu ini dibagi menjadi 4 bagian utama:

### 🖥️ Bagian 1: Fondasi Dashboard Web (Minggu 1-4)
Fokus pada pembangunan antarmuka (UI) yang statis namun informatif. Mempelajari dasar HTML, CSS, JavaScript, dan fondasi React.js untuk membuat komponen dashboard.

**[📂 Lihat Materi →](📘_materi/) | [⚙️ Lihat Praktik →](⚙️_praktik/lab01_static_dashboard/)**

---

### 📡 Bagian 2: Backend & Data Real-Time (Minggu 5-8)
Membangun server backend (Node.js/Express) untuk menyajikan data. Mengintegrasikan protokol IoT (MQTT) dan WebSockets untuk menampilkan data sensor secara *real-time* di dashboard.

**[📂 Lihat Materi →](📘_materi/) | [⚙️ Lihat Praktik →](⚙️_praktik/lab05_hello_nodejs/)**

---

### 📊 Bagian 3: Visualisasi & Machine Learning (Minggu 9-12)
Menyelami visualisasi data canggih (D3.js / Chart.js) untuk data historis (Big Data). Mengintegrasikan model Machine Learning (via API) untuk fitur prediktif pada dashboard.

**[📂 Lihat Materi →](📘_materi/) | [⚙️ Lihat Praktik →](⚙️_praktik/lab09_basic_chart/)**

---

### 🔌 Bagian 4: Integrasi & Deployment (Minggu 13-16)
Menghubungkan aplikasi web dengan perangkat keras (simulasi/prototipe ESP32), menambahkan keamanan (autentikasi), dan mendeploy aplikasi ke cloud.

**[📂 Lihat Materi →](📘_materi/) | [⚙️ Lihat Praktik →](⚙️_praktik/lab13_simple_auth/)**

---

## 💡 64 Proyek Mini
Mata kuliah ini dirancang dengan 4 proyek mini (fitur) per minggu, yang semuanya berkontribusi pada satu proyek akhir: **"Smart Grid Dashboard"**.

* [**Lihat Semua 64 Proyek →**](💡_proyek/)
* [**Lihat Proyek Utama →**](💡_proyek/PROYEK_UTAMA_SMART_GRID/)

---

## 🚀 Quick Start

### Prasyarat
-   Node.js v18+
-   Git
-   VS Code (direkomendasikan)
-   MQTT Broker (mis. Mosquitto, untuk minggu 5+)

### Instalasi

1.  **Clone repositori ini**
    ```bash
    git clone [https://github.com/](https://github.com/)[USERNAME]/web-iot-energy.git
    cd web-iot-energy
    ```

2.  **Masuk ke folder praktik/proyek**
    ```bash
    cd ⚙️_praktik/lab01_static_dashboard
    ```

3.  **Instal dependencies (jika ada)**
    ```bash
    npm install
    ```

4.  **Jalankan aplikasi**
    ```bash
    npm start
    ```

---

## 💻 Tools & Teknologi

* **Frontend:** React, Chart.js, D3.js
* **Backend:** Node.js, Express
* **Database:** PostgreSQL / InfluxDB (Time-Series)
* **Real-Time:** WebSockets, MQTT
* **ML:** TensorFlow.js / Python (via FastAPI)
* **Hardware (Simulasi):** ESP32, Raspberry Pi
* **Deployment:** Docker, Vercel

---

2. Struktur Folder Repositori
Struktur ini didasarkan pada contoh Soft Computing Anda, yang sangat terorganisir dengan baik.



## 📫 Mari Terhubung:
Youtube Channel: https://www.youtube.com/@hafizhhasyhari/videos

* **YouTube:** [Link Channel YouTube Anda]
* **GitHub:** [Link GitHub Anda]
* **Website:** [Link Website/Portfolio Anda]
```
web-iot-energy/
│
├── README.md                      # Halaman utama yang Anda baca di atas
├── SYLLABUS.md                    # Draf silabus 16 minggu lengkap (di bawah)
├── LICENSE
├── .gitignore
├── requirements.txt               # (jika ada dependensi Python untuk ML)
├── package.json                   # (dependensi Node.js)
│
├── 📘_materi/
│   ├── week01_html_css_basics.md
│   ├── week02_javascript_dom.md
│   ├── week03_react_intro.md
│   ├── week05_nodejs_express.md
│   ├── week06_rest_api.md
│   ├── week07_websocket.md
│   ├── week08_mqtt_iot.md
│   ├── week09_data_visualization.md
│   ├── week11_ml_integration_api.md
│   ├── week13_hardware_esp32.md
│   ├── week14_authentication.md
│   ├── week15_deployment_docker.md
│   └── ... (dan seterusnya)
│
├── ⚙️_praktik/
│   ├── lab01_static_dashboard/
│   ├── lab02_js_calculator/
│   ├── lab03_react_components/
│   ├── lab05_hello_nodejs/
│   ├── lab07_realtime_chat/
│   ├── lab08_mqtt_client/
│   ├── lab09_basic_chart/
│   ├── lab11_fetch_ml_model/
│   ├── lab14_login_page/
│   └── ... (dan seterusnya)
│
├── 💡_proyek/
│   ├── PROYEK_UTAMA_SMART_GRID/   # Proyek akhir yang mengintegrasikan semua
│   │
│   ├── week01/
│   │   ├── 001_repo_setup/
│   │   ├── 002_profil_page_html/
│   │   ├── 003_dashboard_layout_css/
│   │   └── 004_publish_github_pages/
│   ├── week02/
│   │   ├── 005_simple_dom_manipulation/
│   │   ├── 006_fetch_api_dummy/
│   │   ├── 007_create_react_app/
│   │   └── 008_first_react_component/
│   ├── week03/
│   │   ├── 009_component_props/
│   │   ├── 010_component_state_hook/
│   │   ├── 011_conditional_rendering/
│   │   └── 012_static_gauge_component/
│   ├── ... (hingga week16)
│   └── week16/
│       ├── 061_final_security_scan/
│       ├── 062_documentation_user/
│       ├── 063_documentation_dev/
│       └── 064_final_video_demo/
│
├── 🔬_penelitian/
│   ├── papers_to_read/
│   ├── case_studies/ (mis. "Web-based SCADA systems")
│   └── theory_notes/
│
├── 🌍_pengabdian/
│   ├── social_impact_ideas/
│   └── community_projects/
│
├── 🎨_karya-seni/
│   ├── ui_ux_design/ (Figma, Sketch)
│   ├── architecture_diagrams/
│   └── assets/ (logo, ikon)
│
├── 📓_catatan/
│   ├── weekly_reflections/
│   ├── interesting_snippets/
│   └── debugging_log/
│
├── 📜_naskah/
│   ├── story_ideas/
│   └── episode_scripts/ (untuk YouTube)
│
└── 📸_media/
    ├── banner.png
    ├── screenshots/
    └── demo_gifs/
```

