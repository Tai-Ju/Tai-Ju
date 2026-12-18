# 👋 Hi, I'm 劉玳如 (Tai-Ju Liu)

> **AI Application Engineer** · Local LLM / RAG · Computer Vision · Healthcare Data Integration<br>
> 生技公司 FDE（Forward Deployed Engineer）｜國立臺北護理健康大學 資訊管理所碩士生（2027 預計畢業）

我把 AI 模型與資料系統**落地成可以每天被使用的工具**：從需求訪談、資料整理、模型或規則設計，到部署給現場人員使用。
6 年醫院實務讓我擅長把「現場的痛點」翻譯成「工程的規格」。

- 🧠 **AI 應用**：地端 LLM + RAG（Ollama、ChromaDB）、YOLOv8 物件偵測、CNN 分類、LLM 助理整合
- 🔗 **資料與系統介接**：FHIR R4／TW Core、RxNorm、ATC、RESTful API、MongoDB／SQL
- 🚀 **工程化落地**：Docker、GitHub Pages／Vercel／Render／Cloud Run 部署，自動化流程（n8n、AutoHotkey、Apps Script）

---

## ⭐ 精選專案

| 專案 | 一句話 | 技術 | Demo |
|---|---|---|---|
| [💊 drug-rag-pipeline](https://github.com/Tai-Ju/drug-rag-pipeline) | 全程離線的地端 LLM 用藥建議系統，支援中英混合查詢（碩士論文主題） | Ollama · ChromaDB · RAG · Python | [▶](https://tai-ju.github.io/drug-rag-pipeline/demo.html) |
| [🫁 chest-xray-ai](https://github.com/Tai-Ju/chest-xray-ai) | YOLOv8 肺炎偵測（mAP50 = 0.973）＋ LeNet／AlexNet／VGG16 分類比較 | PyTorch · Ultralytics · MPS | — |
| [🔎 medication-search-platform](https://github.com/Tai-Ju/medication-search-platform) | 把研究計畫書的用藥條件自動轉成健保藥品代碼清單，含 RxNorm 對應與 FHIR 輸出 | React · Node.js · MongoDB · Python | [▶](https://tai-ju.github.io/medication-search-platform/demo/) |
| [📋 rx-fhir](https://github.com/swiftruru/rx-fhir) | FHIR 電子處方箋桌面應用，對齊 TW Core EMR-IG | Electron · React · TypeScript · FHIR | — |
| [📷 linebot-ocr](https://github.com/Tai-Ju/linebot-ocr) | 拍照 OCR 辨識藥名，LINE 即時回覆藥物擺放位置 | Node.js · OCR · GCP Cloud Run | — |
| [🎓 epa-milestones-tracker](https://github.com/Tai-Ju/epa-milestones-tracker) | 新進藥師 EPA 與學習里程碑評核，多角色 Web App | Google Apps Script | [▶](https://tai-ju.github.io/epa-milestones-tracker/demo.html) |

---

## 🗂️ 所有專案

### 🤖 AI／機器學習
| 專案 | 說明 |
|---|---|
| [drug-rag-pipeline](https://github.com/Tai-Ju/drug-rag-pipeline) | 地端 LLM + RAG 用藥建議，全程離線 |
| [chest-xray-ai](https://github.com/Tai-Ju/chest-xray-ai) | 胸部 X 光肺炎偵測與分類 |
| [deep-learning-homework](https://github.com/Tai-Ju/deep-learning-homework) | MLP／AlexNet／Dropout 調參實驗，TensorBoard 視覺化 |
| [Introduction-to-Information-Science_hw2](https://github.com/Tai-Ju/Introduction-to-Information-Science_hw2) | 慢性腎病預測：Decision Tree vs Logistic Regression，處理 data leakage |
| [ecommerce-crm](https://github.com/Tai-Ju/ecommerce-crm) | 人脈經營 CRM，內建以個人資料為 context 的 LLM 教練 |
| [my-first-linebot](https://github.com/Tai-Ju/my-first-linebot) | GPT-4o 文字兜底＋圖片辨識的 LINE Bot |

### 🏥 醫療資訊系統
| 專案 | 說明 |
|---|---|
| [medication-search-platform](https://github.com/Tai-Ju/medication-search-platform) | 藥品查詢、IFR 案件藥品清單、RxNorm、FHIR Medication |
| [rx-fhir](https://github.com/swiftruru/rx-fhir) | FHIR 電子處方箋桌面應用 |
| [linebot-ocr](https://github.com/Tai-Ju/linebot-ocr) | OCR 藥物位置查詢 LINE Bot |
| [epa-milestones-tracker](https://github.com/Tai-Ju/epa-milestones-tracker) | 藥師訓練 EPA 評核系統 |
| [gas-pharmacy-schedule-system](https://github.com/Tai-Ju/gas-pharmacy-schedule-system) | 藥劑部打卡紀錄查詢系統 |
| [php-inventory-wms](https://github.com/Tai-Ju/php-inventory-wms) | 醫材庫存管理（Laravel 12、REST API） |

### ⚙️ 後端／全端
| 專案 | 說明 |
|---|---|
| [aspnetcore-sqlserver-sp-crud](https://github.com/Tai-Ju/aspnetcore-sqlserver-sp-crud) | ASP.NET Core 8 Web API + SQL Server 預存程序 CRUD |
| [member-message-system](https://github.com/Tai-Ju/member-message-system) | Node.js + Express + MongoDB 會員系統與留言板 |
| [django-practice](https://github.com/Tai-Ju/django-practice) | Django 6 電商小站 |
| [bmi-calculator](https://github.com/Tai-Ju/bmi-calculator) | CLI → FastAPI 的學習歷程 |
| [demo-first-streamlit](https://github.com/Tai-Ju/demo-first-streamlit) | Streamlit + Google Sheets CRUD 儀表板 |
| [ruru-cv](https://github.com/Tai-Ju/ruru-cv) | 個人履歷網站 |

### 🔁 流程自動化
| 專案 | 說明 |
|---|---|
| [autohotkey-scripts](https://github.com/Tai-Ju/autohotkey-scripts) | 調閱單電子化：Print-to-PDF 攔截、合併、備份（自動化率約 95%） |

### 📊 資料分析與模擬（課程專題）
| 專案 | 說明 |
|---|---|
| [Information-Systems-Planning-and-Management_MTR](https://github.com/Tai-Ju/Information-Systems-Planning-and-Management_MTR) | ADC 藥櫃系統流程挖掘互動儀表板 |
| [Introduction-to-Information-Science_MTR](https://github.com/Tai-Ju/Introduction-to-Information-Science_MTR) | TDM 治療藥物監測互動式 EDA |
| [Introduction-to-Information-Science_cw](https://github.com/Tai-Ju/Introduction-to-Information-Science_cw) | 線性規劃：生產利潤最大化 |
| [Introduction-to-Information-Science_hw](https://github.com/Tai-Ju/Introduction-to-Information-Science_hw) | Pandas 資料分析學習筆記 |
| [system-simulation](https://github.com/Tai-Ju/system-simulation) | 系統模擬課程模組的 Python 重現 |
| [epiDEM-SEIR-RPA](https://github.com/Tai-Ju/epiDEM-SEIR-RPA) | SEIR 傳染病擴散模擬（NetLogo ABM） |

---

## 💻 技術能力

**AI／資料**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Ultralytics](https://img.shields.io/badge/YOLOv8-111F68?style=flat)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=flat)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)

**語言與框架**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![.NET](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat&logo=dotnet&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)

**資料庫與部署**
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GCP](https://img.shields.io/badge/Cloud_Run-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat&logo=github&logoColor=white)

**醫療資料標準**：FHIR R4、TW Core IG、HL7、RxNorm、WHO ATC、ICD、LOINC

## 📜 證照
- AI 應用規劃師 初級能力鑑定（iPAS）
- 醫學資訊管理師（台灣醫學資訊學會）
- TQC 資訊科技 Python（TQC-DK）

## 📫 聯絡方式
📧 [lulu@lufolio.dev](mailto:lulu@lufolio.dev)　💼 [LinkedIn](https://www.linkedin.com/in/tai-ju-liu/)　🌐 [Portfolio](https://lulu.lufolio.dev)　📄 [履歷網站](https://lulucv.lufolio.dev)　🤗 [Hugging Face](https://huggingface.co/ruru0116)

---
*Turning real-world workflows into AI systems people actually use.*
