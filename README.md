# 🌍 TempoSphere — See the Air, Understand the Earth

### 🛰️ Created by Team **RunaWare** for the 2025 NASA Space Apps Challenge

TempoSphere is a web-based platform that visualizes and forecasts air quality in real time by combining **NASA TEMPO satellite data**, **ground sensors**, and **weather information**.  
Our goal is simple yet ambitious: **to make invisible pollution visible**, empowering people and communities to take action for a cleaner atmosphere.

---

## 🧠 Problem

Every day, billions of people breathe air filled with **invisible pollutants** such as NO₂, O₃, and PM2.5 that damage our health — yet most don’t even know what they’re breathing.  
Lack of clear, accessible information makes it difficult for citizens to protect themselves or push for change.

According to the **World Health Organization**, more than **99% of the world’s population** lives in areas exceeding safe air quality levels.

> “The air we can’t see is silently shaping our health.”

---

## 💡 Our Solution

**TempoSphere** transforms complex atmospheric data into **simple, interactive visualizations** and real-time predictions.

### Core Features
- 🌐 **Global air quality map** with real-time NASA + OpenAQ data  
- 📈 **Forecasts** for upcoming days using machine learning models  
- 🚨 **Health alerts** when pollution exceeds WHO thresholds  
- 📚 **Educational zone** to raise awareness about pollution and its effects  
- 🏙️ **City ranking** by pollution levels (PM2.5, NO₂, O₃, etc.)

> Powered by NASA TEMPO, MERRA-2, AIRS, OpenAQ, and NOAA APIs.

---

## ⚙️ How It Works

TempoSphere integrates multiple datasets through a modern cloud architecture:

1. **NASA TEMPO + MERRA-2 + AIRS** → Satellite data (NO₂, O₃, aerosols, humidity)  
2. **OpenAQ + NOAA** → Ground and weather data  
3. **Backend (Node.js + Express)** → Normalizes and merges data sources  
4. **Database (PostgreSQL)** → Stores historical records and alerts  
5. **Frontend (React + TailwindCSS + DaisyUI)** → Displays interactive maps and graphs  
6. **Machine Learning (LSTM / Random Forest)** → Predicts future air quality

> From space to your screen — in real time.

---

## 📊 Data Sources

| Source | Description | Type | Access |
|--------|-------------|------|--------|
| 🛰️ **NASA TEMPO** | Tropospheric gases (NO₂, O₃, HCHO, Aerosols) | Near real-time | [Earthdata TEMPO](https://earthdata.nasa.gov/) |
| ☁️ **MERRA-2** | Meteorological & atmospheric reanalysis | 1–3h intervals | [NASA GES DISC](https://disc.gsfc.nasa.gov/) |
| 🌡️ **AIRS** | Temperature, humidity, CO₂, CH₄ | Daily | [LAADS DAAC](https://ladsweb.modaps.eosdis.nasa.gov/) |
| 🌍 **OpenAQ** | Ground air quality sensors (PM2.5, PM10, NO₂, SO₂, O₃) | Live | [openaq.org](https://openaq.org) |
| 🌦️ **NOAA Weather API** | Temperature, humidity, wind | Live | [noaa.gov](https://www.noaa.gov/) |
| 🏥 **WHO Guidelines** | Safe exposure thresholds | Static | [who.int](https://www.who.int/data) |

---

## 🧩 Architecture Overview

