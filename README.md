# 💻 Device Analytics System - Interactive Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analysis](https://img.shields.io/badge/Data_Analysis-005571?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data_Visualization-20B2AA?style=for-the-badge)

**[🔗 View Live Interactive Dashboard](https://app.powerbi.com/groups/me/reports/6af49388-2db6-4791-90b1-aa10f3f10dad/70c9f066060770908195?experience=power-bi)** | **[📊 Download Dataset](https://www.kaggle.com/datasets/paperxd/all-computer-prices)**

---

## 📌 Project Overview
The **Device Analytics System** is a comprehensive, multi-page Power BI dashboard designed to evaluate the performance, pricing, and hardware specifications of various tech devices (Laptops & Desktops) across premium brands. 

This project transforms raw hardware pricing and specification data into actionable business intelligence, allowing users to understand market trends, brand positioning, and hardware standards over time. It is structured to provide both high-level financial metrics and deep-dive technical insights.

### 🎯 Core Objectives
* **Market Analysis:** Compare specifications and pricing strategies across top-tier brands (Apple, Razer, MSI, Dell, ASUS, Lenovo, etc.).
* **Trend Identification:** Observe how hardware standards (display sizes, CPU/GPU capabilities, storage types) have evolved over recent release years.
* **Consumer Insights:** Identify the best value brands, most reliable brands, and market leaders in specific hardware categories to aid purchasing or product development decisions.

---

## 🛠️ Tools & Technologies Used
* **Data Visualization & BI:** Power BI
* **Data Transformation:** Power Query (ETL processes, data cleaning, and formatting)
* **Metric Formulation:** DAX (Data Analysis Expressions) for creating dynamic measures and KPIs
* **Data Source:** [All Computer Prices Dataset (Kaggle)](https://www.kaggle.com/datasets/paperxd/all-computer-prices)

---

## 📈 Dashboard Architecture & Key Pages
The dashboard features an intuitive, app-like landing page that navigates to 5 distinct analytical modules:

### 1. 📊 Device Performance (Main Insight View)
*The central hub for high-level market overviews and financial metrics.*
* **Key Metrics:** Total Revenue, Average Refresh Rate (98.46 Hz), Average Weight.
* **Core Visuals:** Revenue breakdown by Device Type, Average price across brands, Price trends over release years, and Warranty duration analysis.
* **Dynamic Insights:** Automatically identifies the *Best Value Brand* (Acer), *Lightest Device* (Gigabyte), and *Most Reliable Brand* (Lenovo).

### 2. 🖥️ Display Metrics
*Deep dive into screen technology, sizes, and visual clarity.*
* **Key Metrics:** Average Display Size (20.13 inches), Maximum Refresh Rate (240 Hz).
* **Core Visuals:** Distribution of display tech (LED, OLED, IPS, etc.), Total display real estate by brand, and most common screen resolutions.
* **Dynamic Insights:** Highlights the *Largest Display* (34 inch), *Brand with Largest Display*, and *Common Display Type* (LED).

### 3. 🧠 CPU Performance
*Analyzing processing power, cores, and clock speeds.*
* **Key Metrics:** Highest CPU Cores (28), Max Boost Speed (4.50 GHz), Average CPU Tier.
* **Core Visuals:** Treemap mapping Average CPU Boost by Brand, Average CPU Tier scaling, Boost speed evolution, and CPU Cores vs Threads comparison.
* **Dynamic Insights:** Identifies the *Top CPU Brand* (Apple) and *Fastest Boost Device* (Dell).

### 4. 🎮 GPU Performance
*Evaluating graphical capabilities and market share.*
* **Key Metrics:** Max VRAM (16 GB), Average GPU Tier, Total GPU count.
* **Core Visuals:** GPU Tier share, GPU Brand market share, GPU distribution across Desktop vs. Laptop, and Average GPU Tier trends.
* **Dynamic Insights:** Identifies the overall *Best GPU* and *Fastest Refresh GPU*.

### 5. 💾 RAM & Storage
*Assessing memory distribution and storage capacities.*
* **Key Metrics:** Max Storage (4 TB), Average RAM (39.71 GB), Average Storage Drives.
* **Core Visuals:** Average RAM capacity treemap, Waterfall correlation chart (RAM size vs. Average Price), Storage Type distribution, and Average Storage capacity by brand.
* **Dynamic Insights:** Pinpoints *Top Storage Type* (NVMe) and *Premium RAM* tier (144 GB).

---

## 💡 Key Analytical Findings
1. **The NVMe Standard:** NVMe storage has become the undisputed standard for modern devices, greatly outpacing traditional SSDs and HDDs, commanding 45% of the distribution.
2. **Predictable Price Scaling:** There is a direct, linear correlation between increased RAM capacity and average device price, heavily influencing pricing tiers.
3. **GPU Market Dominance:** NVIDIA holds a significant majority (~54.7%) of the GPU market share across the analyzed devices.
4. **Premium Positioning:** Apple consistently ranks highest in average CPU boost and default RAM capacity, placing it firmly in the premium hardware tier.

---
*If you have any questions about the data modeling, DAX measures, or design choices used in this project, feel free to reach out!*
