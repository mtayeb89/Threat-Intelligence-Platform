# ThreatIntel Platform — IOC Analysis Dashboard

**Threat Intelligence Aggregation & IOC Analysis Platform**

---

## 🇬🇧 English

### What is this?

A full-stack **Cyber Threat Intelligence (CTI)** platform that collects, aggregates, and analyzes **Indicators of Compromise (IOCs)** — IP addresses, domains, URLs, and file hashes — from multiple threat intelligence sources. Designed for SOC analysts, threat hunters, and security researchers.

---

### Features

| Feature | Description |
|---|---|
| 🔎 **IOC Analysis** | Supports IP, Domain, URL, MD5, SHA1, SHA256 |
| 🧾 **Multi-Source Enrichment** | VirusTotal + AbuseIPDB APIs |
| 📊 **Threat Scoring** | Composite 0–100 score with 5 risk bands |
| 📈 **Visual Dashboard** | Gauge, bar chart, donut chart, timeline |
| 🗄️ **Persistent Storage** | SQLite with full query history |
| 🔌 **REST API** | FastAPI with OpenAPI docs at `/docs` |

### Threat Score Bands

```
0–20   → ✅ Clean
21–50  → 🟦 Low Risk
51–70  → ⚠️  Medium Risk
71–90  → 🔶 High Risk
91–100 → 🔴 Critical Threat
```

---

### Project Structure

```
threat-intel-platform/
├── backend/
│   ├── main.py                  # FastAPI app entry point
│   ├── routes/
│   │   ├── analyze.py           # POST /analyze, GET /ioc/{value}
│   │   ├── history.py           # GET /history
│   │   └── health.py            # GET /health
│   ├── services/
│   │   ├── virustotal.py        # VirusTotal API connector
│   │   ├── abuseipdb.py         # AbuseIPDB API connector
│   │   ├── aggregator.py        # Orchestrates all sources
│   │   └── scoring.py           # Threat scoring engine
│   └── database/
│       └── db.py                # SQLite init + connection
├── frontend/
│   └── dashboard.html           # Standalone interactive dashboard
├── utils/
│   └── validators.py            # IOC type detection + validation
├── config.py                    # Environment variable loader
├── requirements.txt
└── README.md
```

---

### Quick Start

#### 1. Install dependencies

```bash
pip install -r requirements.txt
```

#### 2. Set API keys

```bash
# Create a .env file:
VT_API_KEY=your_virustotal_api_key_here
ABUSEIPDB_API_KEY=your_abuseipdb_api_key_here
```

Get free API keys:
- VirusTotal: https://www.virustotal.com/gui/join-us
- AbuseIPDB: https://www.abuseipdb.com/register

#### 3. Run the backend

```bash
uvicorn backend.main:app --reload --port 8000
```

#### 4. Open the dashboard

Open `frontend/dashboard.html` in your browser, or serve it:

```bash
python -m http.server 3000 --directory frontend/
```

API docs available at: `http://localhost:8000/docs`

---

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/analyze` | Analyze an IOC |
| `GET` | `/history` | Get query history |
| `GET` | `/ioc/{value}` | Fetch cached IOC result |
| `GET` | `/health` | Service health check |

#### Example Request

```bash
curl -X POST http://localhost:8000/analyze \
  -H "Content-Type: application/json" \
  -d '{"ioc": "8.8.8.8"}'
```

#### Example Response

```json
{
  "ioc": "8.8.8.8",
  "type": "ip",
  "threat_score": 5,
  "risk_level": "Clean",
  "risk_color": "#00c9a7",
  "country": "US",
  "tags": ["clean"],
  "sources": {
    "virustotal": { "positives": 0, "total": 72, ... },
    "abuseipdb":  { "confidence": 0, "total_reports": 0, ... }
  },
  "analyzed_at": "2025-01-01T00:00:00Z"
}
```

---

### Demo Mode

The dashboard works **without a backend**. When the API is unreachable, it generates realistic demo results based on the input so you can explore the UI and scoring system immediately.

---

### Security Notes

- API keys are loaded from environment variables — never hardcoded
- All IOC inputs are validated and type-checked before processing
- Rate limiting inherited from upstream API providers
- Query logs never store API keys or credentials

---

### Roadmap / Advanced Enhancements

- [ ] AlienVault OTX + Shodan integration
- [ ] MITRE ATT&CK tactic mapping
- [ ] ML-based anomaly scoring
- [ ] SOC alert integration (Email / Slack / Telegram)
- [ ] PDF / CSV report export
- [ ] Docker Compose deployment
- [ ] Role-based access control (RBAC)

---

### Skills Demonstrated

- **Cyber Threat Intelligence (CTI)** — IOC analysis, threat scoring, multi-source aggregation
- **API Integration** — VirusTotal, AbuseIPDB REST APIs
- **Backend Development** — FastAPI, async Python, SQLite
- **Security Engineering** — Input validation, secure key management
- **Frontend Development** — Vanilla JS dashboard, SVG visualizations

---

---

## 🇸🇦 العربية

### ما هو هذا المشروع؟

منصة **استخبارات التهديدات السيبرانية (CTI)** متكاملة تقوم بجمع وتجميع وتحليل **مؤشرات الاختراق (IOCs)** — عناوين IP والنطاقات والروابط وهاشات الملفات — من مصادر متعددة لاستخبارات التهديدات. مصممة لمحللي مركز العمليات الأمنية (SOC) وصائدي التهديدات والباحثين الأمنيين.

---

### المميزات

| الميزة | الوصف |
|---|---|
| 🔎 **تحليل المؤشرات** | يدعم IP، Domain، URL، MD5، SHA1، SHA256 |
| 🧾 **إثراء متعدد المصادر** | واجهات VirusTotal و AbuseIPDB |
| 📊 **نظام تسجيل التهديدات** | درجة مركبة من 0-100 مع 5 مستويات خطر |
| 📈 **لوحة تحكم مرئية** | مقياس، رسم بياني شريطي، مخطط دائري، جدول زمني |
| 🗄️ **تخزين دائم** | SQLite مع سجل كامل للاستعلامات |
| 🔌 **واجهة API** | FastAPI مع توثيق OpenAPI |

### نطاقات درجة التهديد

```
0–20   → ✅ آمن
21–50  → 🟦 خطر منخفض
51–70  → ⚠️  خطر متوسط
71–90  → 🔶 خطر عالٍ
91–100 → 🔴 تهديد حرج
```

---

### هيكل المشروع

```
threat-intel-platform/
├── backend/
│   ├── main.py                  # نقطة دخول تطبيق FastAPI
│   ├── routes/
│   │   ├── analyze.py           # POST /analyze, GET /ioc/{value}
│   │   ├── history.py           # GET /history - سجل الاستعلامات
│   │   └── health.py            # GET /health - فحص الحالة
│   ├── services/
│   │   ├── virustotal.py        # موصّل VirusTotal API
│   │   ├── abuseipdb.py         # موصّل AbuseIPDB API
│   │   ├── aggregator.py        # تنسيق جميع المصادر
│   │   └── scoring.py           # محرك حساب درجة التهديد
│   └── database/
│       └── db.py                # تهيئة SQLite والاتصال
├── frontend/
│   └── dashboard.html           # لوحة التحكم التفاعلية المستقلة
├── utils/
│   └── validators.py            # اكتشاف نوع المؤشر والتحقق منه
├── config.py                    # تحميل متغيرات البيئة
├── requirements.txt
└── README.md
```

---

### البدء السريع

#### 1. تثبيت المتطلبات

```bash
pip install -r requirements.txt
```

#### 2. إعداد مفاتيح API

```bash
# أنشئ ملف .env:
VT_API_KEY=مفتاح_virustotal_هنا
ABUSEIPDB_API_KEY=مفتاح_abuseipdb_هنا
```

احصل على مفاتيح مجانية:
- VirusTotal: https://www.virustotal.com/gui/join-us
- AbuseIPDB: https://www.abuseipdb.com/register

#### 3. تشغيل الخادم الخلفي

```bash
uvicorn backend.main:app --reload --port 8000
```

#### 4. فتح لوحة التحكم

افتح `frontend/dashboard.html` في المتصفح، أو قم بخدمتها:

```bash
python -m http.server 3000 --directory frontend/
```

توثيق API متاح على: `http://localhost:8000/docs`

---

### نقاط API

| الطريقة | المسار | الوصف |
|---|---|---|
| `POST` | `/analyze` | تحليل مؤشر اختراق |
| `GET` | `/history` | جلب سجل الاستعلامات |
| `GET` | `/ioc/{value}` | جلب نتيجة مؤشر محفوظ |
| `GET` | `/health` | فحص حالة الخدمة |

---

### الوضع التجريبي

تعمل لوحة التحكم **بدون خادم خلفي**. عندما لا يكون API متاحاً، تُولّد نتائج تجريبية واقعية بناءً على المدخلات حتى تتمكن من استكشاف الواجهة ونظام التسجيل فوراً.

---

### اعتبارات الأمان

- مفاتيح API محملة من متغيرات البيئة — لا تُرمَّز أبداً في الكود
- جميع مدخلات المؤشرات يتم التحقق منها وتصنيف نوعها قبل المعالجة
- تحديد المعدل موروث من مزودي API الخارجيين
- سجلات الاستعلام لا تخزّن مفاتيح API أو بيانات الاعتماد

---

### خارطة الطريق / تحسينات متقدمة

- [ ] تكامل AlienVault OTX + Shodan
- [ ] ربط تكتيكات MITRE ATT&CK
- [ ] نظام كشف الشذوذ بالتعلم الآلي
- [ ] تكامل تنبيهات SOC (بريد إلكتروني / Slack / Telegram)
- [ ] تصدير تقارير PDF / CSV
- [ ] نشر Docker Compose
- [ ] التحكم في الوصول القائم على الأدوار (RBAC)

---

### المهارات المُظهَرة

- **استخبارات التهديدات السيبرانية (CTI)** — تحليل مؤشرات الاختراق والتقييم متعدد المصادر
- **تكامل API** — واجهات VirusTotal وAbuseIPDB
- **تطوير الخادم الخلفي** — FastAPI، Python غير المتزامن، SQLite
- **هندسة الأمان** — التحقق من المدخلات، إدارة المفاتيح الآمنة
- **تطوير الواجهة الأمامية** — لوحة تحكم JavaScript، رسوم SVG

---

*Built for cybersecurity portfolio demonstration. Use responsibly and in accordance with the terms of service of integrated APIs.*
