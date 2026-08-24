# 🎬 YouTube Gaza Comments Collector

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-3776AB.svg?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg?style=flat&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![yt-dlp](https://img.shields.io/badge/Extractor-yt--dlp-FF0000.svg?style=flat&logo=youtube&logoColor=white)](https://github.com/yt-dlp/yt-dlp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Dataset Size](https://img.shields.io/badge/Dataset-105K%2B_Comments-blue.svg)](#-data-collection-statistics)

A high-performance Python automated data pipeline designed to extract, process, and structure large-scale YouTube video comments, replies, and video metadata from major news channels (such as Al Jazeera). Built specifically for NLP research, sentiment analysis, and social media public opinion tracking regarding events in Gaza.

---

## 📌 Project Overview

**YouTube Gaza Comments Collector** provides a scalable scraping workflow that automatically navigates YouTube channel video directories, extracts video metadata (upload date, total view count, video ID, title), and gathers full comment trees (main comments and nested replies).

It features robust error-handling mechanisms to bypass live streams, age-restricted content, and extraction limits while dynamically monitoring progress using interactive progress bars.

---

## ✨ Key Features

- **📂 Channel-Wide Scraping:** Automatically extracts flat video link entries across channel uploads.
- **💬 Full Comment Tree Extraction:** Preserves hierarchy between main comments and threaded replies using comment parent IDs (`cid`).
- **🛡️ Intelligent Filtering:** Automatically filters out ongoing live streams and age-restricted videos to prevent process interruption.
- **📊 Real-Time Progress Tracking:** Integrates `tqdm` progress visualization for continuous metrics update (total comments + replies captured).
- **💾 UTF-8 JSON Export:** Output datasets are exported into formatted, UTF-8 encoded JSON suitable for Natural Language Processing (NLP), text mining, and Arabic sentiment analysis.

---

## 🛠️ Tech Stack & Dependencies

- **Language:** Python 3.8+
- **Notebook Environment:** Jupyter Notebook / Google Colab
- **Core Libraries:**
  - `yt-dlp`: Fast metadata and video link extraction.
  - `youtube-comment-downloader`: Generator-based YouTube comment scraping without API quota restrictions.
  - `tqdm`: Interactive progress bar indicators.
  - `json` & `datetime`: Built-in data serialization and date formatting.

---

## 📊 Data Collection Statistics

Below are the aggregated metrics from the recent dataset extraction targeting YouTube news content:

| Metric | Recorded Value | Description |
| :--- | :---: | :--- |
| **Target Channel** | `@aljazeera` | Main YouTube news video feed |
| **Total Videos Processed** | **561** | Analyzed news video entries |
| **Top-Level Comments** | **90,242** | Direct video comments |
| **Thread Replies** | **15,367** | Nested user reply comments |
| **Total Collected Comments** | **105,609** | Combined comments & replies |
| **Total Aggregated Video Views** | **45,679,629** | Sum of views across collected videos |
| **Max Video View Count** | **5,809,115** | Highest individual video view count |
| **Output File Size** | **~28.0 MB** | Standard formatted `comments_output.json` |

---

## 📁 Repository Structure

```text
YouTube_Gaza_Comments_Collector/
├── YouTube_Comments_Collector.ipynb   # Main Jupyter Notebook (recommended)
├── code.ipynb                        # Alternative Jupyter Notebook executable
├── code.txt                          # Raw source code script
├── comments_output.json              # Extracted structured dataset (~28 MB)
└── README.md                         # Project documentation
```

---

## 🚀 Quick Start Guide

### 1. Prerequisites

Ensure Python 3.8 or higher is installed on your environment.

### 2. Installation

Clone the repository and install the required dependencies:

```bash
pip install yt-dlp youtube-comment-downloader tqdm
```

### 3. Execution

#### Option A: Using Jupyter Notebook (Recommended)
Launch Jupyter Notebook and run `YouTube_Comments_Collector.ipynb`:

```bash
jupyter notebook YouTube_Comments_Collector.ipynb
```

#### Option B: Using Python Script
Run directly from terminal or IDE:

```bash
python code.txt
```

---

## 📄 Output Data Schema (`comments_output.json`)

The output data is serialized as a JSON array of video objects with nested comments:

```json
[
  {
    "id": "VIDEO_ID_HERE",
    "title": "Sample News Video Title",
    "publish_date": "23/08/2026",
    "view_count": 125000,
    "comments": [
      {
        "author": "@username",
        "text": "Main top-level comment text...",
        "replies": [
          {
            "author": "@reply_user",
            "text": "Nested reply text..."
          }
        ]
      }
    ]
  }
]
```

---

## 📜 Disclaimer & License

This project is created strictly for research and academic purposes (NLP, sentiment analysis, and social science research). Please comply with YouTube's Terms of Service when harvesting data.

Distributed under the **MIT License**. See `LICENSE` for more information.
