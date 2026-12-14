# Digital Twin ICU

**Machine Learning Models for Predicting Postoperative Complications — an educational and research tool**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://digital-twin-icu.streamlit.app)

> ⚠️ **Disclaimer.** Digital Twin ICU is an educational and research tool. It is not a medical device and must not be used for clinical decision-making. Model performance on external data (VitalDB) is substantially lower than on training data — see [Model Performance](#-model-performance).

---

## 🎯 Overview

**Digital Twin ICU** is a machine learning system for predicting postoperative complications in surgical patients, built for teaching clinical reasoning about perioperative risk. It contains **32 pre-trained Random Forest models** across **5 surgical specialties**:

- 🫀 **Cardiac Surgery** (7 models)
- 🏥 **Abdominal Surgery** (7 models)
- 🫁 **Thoracic Surgery** (6 models)
- 🩸 **Vascular Surgery** (6 models)
- 🦴 **Orthopedic Surgery** (6 models)

### Predicted Complications

**Universal Complications:**
- Acute Kidney Injury (AKI)
- Delirium
- Infection
- Respiratory Complications

**Specialty-Specific:**
- **Cardiac:** Atrial Fibrillation (AF), Low Cardiac Output (LCO), Stroke
- **Abdominal:** Anastomotic Leak, Ileus, VTE
- **Thoracic:** Air Leak, Atelectasis
- **Vascular:** Amputation, Thrombosis
- **Orthopedic:** Prosthetic Joint Infection (PJI), VTE

The web app also includes thromboprophylaxis (VTE) recommendations aligned with the ESAIC 2024 guidelines (Eur J Anaesthesiol 2024; 41:561–569).

---

## 🚀 Quick Start

### Option 1: Web Application (Easiest)

Open the live Streamlit app:
**[https://digital-twin-icu.streamlit.app](https://digital-twin-icu.streamlit.app)**

No installation required. Accept the educational disclaimer, select the surgery type, enter patient data and view the predicted risks.

> The free Streamlit Cloud tier puts the app to sleep after inactivity. If you see a "wake up" screen, click the button and wait about a minute.

### Option 2: Google Colab

Ready-made scripts for running the app in Google Colab (used in the BUS-18 masterclass) are in [`google_colab/`](google_colab/):
- [`Google_Colab_Complete.py`](google_colab/Google_Colab_Complete.py) — full version
- [`Google_Colab_ICU_Digital_Twin.py`](google_colab/Google_Colab_ICU_Digital_Twin.py) — basic version

Instructions are at the top of each script; step-by-step guidance in Ukrainian is in [`docs/Цифра_близнюк_Google_Colab.md`](docs/Цифра_близнюк_Google_Colab.md).

### Option 3: Local Installation

```bash
# Clone repository
git clone https://github.com/paracelsus12-crypto/digital-twin-icu.git
cd digital-twin-icu

# Install dependencies
pip install -r web_app/requirements.txt

# Run Streamlit app
streamlit run web_app/streamlit_app_full.py

# Open browser to http://localhost:8501
```

---

## 📊 Model Performance

### Cardiac Surgery Models
| Complication | Training AUC | External Validation AUC |
|---|---|---|
| Atrial Fibrillation (AF) | 0.935 | 0.72 |
| Acute Kidney Injury (AKI) | 0.925 | 0.68 |
| Delirium | 0.910 | 0.71 |
| Low Cardiac Output (LCO) | 0.920 | 0.69 |
| Infection | 0.913 | 0.65 |
| Respiratory | 0.925 | 0.73 |
| Stroke | 0.890 | 0.71 |

### Abdominal Surgery Models
| Complication | Training AUC | External Validation AUC |
|---|---|---|
| Anastomotic Leak | 0.940 | 0.61 |
| Acute Kidney Injury (AKI) | 0.914 | 0.58 |
| Ileus | 0.920 | 0.52 |
| Infection | 0.934 | 0.49 |
| Delirium | 0.919 | 0.69 |
| Respiratory | 0.907 | 0.55 |
| VTE | 0.928 | 0.63 |

### Thoracic Surgery Models
| Complication | Training AUC | External Validation AUC |
|---|---|---|
| Air Leak | 0.921 | 0.59 |
| Atelectasis | 0.928 | 0.64 |
| Acute Kidney Injury (AKI) | 0.925 | 0.59 |
| Delirium | 0.910 | 0.62 |
| Infection | 0.913 | 0.53 |
| Respiratory | 0.909 | 0.64 |

External validation tables for vascular and orthopedic models are in preparation. Per-model metrics are stored in [`data/metrics/`](data/metrics/).

### Interpreting these results

External validation was performed on the open **VitalDB** dataset (6,388 surgical patients, Seoul National University Hospital). External AUCs (0.49–0.73) are markedly lower than training AUCs, indicating limited transferability between populations and clinical practices. This is a key limitation and the main focus of further work: recalibration and retraining on broader multicentre data.

---

## 💾 Features & Input Data

### Patient Features (18–20 per surgery type)

**Demographics:**
- Age, Sex, BMI, Weight, Height

**Preoperative Labs:**
- Creatinine, Hemoglobin, Glucose, Albumin

**Comorbidities:**
- Diabetes, Hypertension, CKD Stage, COPD, Smoking Status

**Clinical:**
- ASA Class, Emergency Status, Surgery Duration

**Specialty-Specific:**
- FEV1% (Thoracic), VATS vs Open (Thoracic), Laparoscopic vs Open (Abdominal)

---

## 🔧 Usage Examples

### Example 1: Web App
1. Visit [https://digital-twin-icu.streamlit.app](https://digital-twin-icu.streamlit.app)
2. Accept the educational disclaimer
3. Select surgery type (Cardiac, Abdominal, Thoracic, Vascular, Orthopedic)
4. Enter patient data
5. View risk scores and visualizations for all relevant complications

### Example 2: Loading a model in Python

```python
import joblib

# Each model is a scikit-learn RandomForestClassifier saved with joblib
model = joblib.load('models/cardiac/model_cardiac_af_v2.pkl')

# Inspect the features the model expects
print(model.feature_names_in_)

# Prepare a pandas DataFrame with exactly these columns, then:
# risk = model.predict_proba(patient_df)[:, 1]
```

The web app loads the newest available version of each model (`_v3` → `_v2` → base); see [`web_app/streamlit_app_full.py`](web_app/streamlit_app_full.py).

---

## 📁 Project Structure

```
digital-twin-icu/
├── README.md                     ← You are here
├── LICENSE                       (MIT License + disclaimer)
├── CITATION.cff                  (Citation metadata)
│
├── web_app/
│   ├── streamlit_app_full.py     (Main web application, v3.1)
│   ├── streamlit_app_hybrid.py   (Hybrid version)
│   ├── streamlit_app_fixed.py    (Cardiac-only version)
│   └── requirements.txt          (Dependencies)
│
├── models/
│   ├── cardiac/                  (7 models)
│   ├── abdominal/                (7 models)
│   ├── thoracic/                 (6 models)
│   ├── vascular/                 (6 models)
│   ├── orthopedic/               (6 models)
│   └── model_*.pkl               (early cardiac models used by the hybrid/fixed apps)
│
├── data/
│   ├── training/                 (Training datasets, CSV)
│   └── metrics/                  (Model metrics, JSON)
│
├── google_colab/                 (Scripts for running in Google Colab)
├── presentations/                (Slides, PPTX)
├── docs/                         (Documentation and teaching materials, Ukrainian)
└── Валідація_ФП_1_ipynb.ipynb    (Validation notebook, atrial fibrillation)
```

---

## 📖 Educational Materials

Teaching materials are in Ukrainian and were developed for the BUS-18 masterclass (18th British-Ukrainian Symposium on Anaesthesiology).

### For Medical Students & Residents
- **[Materials for masterclass participants](docs/Для%20учасників%20майстер-класу.md)**
- **[Case tests](docs/Кейси_тест.md)** — test your clinical judgment

### For Educators
- **[BUS-18 masterclass instructions](docs/Інструкція%20для%20БУС-18%20Майстер-класу.md)**
- **[Masterclass plan](docs/Майстер_клас_БУС_план.md)**
- **[Full package description](docs/README.md)**

### For Researchers
- **[Full version: technical description](docs/ICU%20DIGITAL%20TWIN%20-%20ПОВНА%20ВЕРСІЯ.md)**
- **[Cardiac model in Streamlit](docs/Кардіо_модель_Streamlit.md)**
- **[Validation notebook](Валідація_ФП_1_ipynb.ipynb)**
- **[Conference slides](presentations/)**

---

## 🤖 How It Was Built

This project was developed by a clinician (anaesthesiologist-intensivist), not a professional software engineer, with substantial help from AI coding assistants — primarily **Claude (Anthropic)**.

**Author's role:** clinical problem definition, choice of complications and predictors, data preparation, interpretation of validation results, and checking all clinical content against current guidelines.

**AI assistant's role:**
- writing the code for data preparation, model training and validation (scikit-learn);
- adapting VitalDB data for external validation;
- building the Streamlit web application (input forms, risk visualization, disclaimer gate);
- auditing the VTE recommendations against ESAIC 2024 and implementing the corrections;
- setting up the GitHub repository, Streamlit Cloud deployment and documentation.

All clinical content was reviewed by the author; final decisions on every change were made by the author.

---

## 🌍 Citing This Work

If you use Digital Twin ICU in your research or teaching, please cite:

### BibTeX
```bibtex
@software{mazur2026digital,
  author = {Mazur, Andrii P.},
  title = {Digital Twin ICU: Machine Learning Prediction of Postoperative Complications},
  year = {2026},
  url = {https://github.com/paracelsus12-crypto/digital-twin-icu}
}
```

### APA
Mazur, A. P. (2026). Digital Twin ICU: Machine learning prediction of postoperative complications. *GitHub*. https://github.com/paracelsus12-crypto/digital-twin-icu

---

## 💬 Support & Feedback

- **GitHub Issues**: [Report bugs or request features](https://github.com/paracelsus12-crypto/digital-twin-icu/issues)
- **Email**: paracelsus12@gmail.com

Contributions are welcome: fork the repository, create a feature branch, and open a Pull Request.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details, including the disclaimer.

MIT License allows:
- ✅ Academic use
- ✅ Commercial use
- ✅ Modification
- ✅ Distribution
- ⚠️ Requires attribution

---

## 🙏 Acknowledgments

### Development
- Prof. Andrii P. Mazur, MD, PhD
- M.M. Amosov National Institute of Cardiovascular Surgery, Kyiv
- Department of Anesthesiology, Resuscitation and Extracorporeal Treatment Methods

### Data & Validation
- **VitalDB Dataset**: Seoul National University Hospital (CC BY 4.0)
- [Lee HC, et al. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients. Sci Data. 2022;9:279](https://doi.org/10.1038/s41597-022-01411-5)

### Technical Stack
- **Python**: [python.org](https://www.python.org)
- **scikit-learn**: [scikit-learn.org](https://scikit-learn.org)
- **Streamlit**: [streamlit.io](https://streamlit.io)
- **Pandas**: [pandas.pydata.org](https://pandas.pydata.org)

---

## 🔗 Related Resources

### Related Projects
- **[Virtual ICU Monitor](https://virtual-icu-react.vercel.app)** — ICU simulator with clinical scores and cardiac surgery modules ([source](https://github.com/paracelsus12-crypto/virtual-icu-react))

### External Links
- [M.M. Amosov National Institute of Cardiovascular Surgery](https://www.cardiac.kiev.ua)
- [Bogomolets National Medical University](https://www.nmu.ua)
- [ESAIC (European Society of Anaesthesiology and Intensive Care)](https://www.esaic.org)

---

## 📞 Contact

**Prof. Andrii P. Mazur, MD, PhD**
- Email: paracelsus12@gmail.com
- Institution: M.M. Amosov National Institute of Cardiovascular Surgery, Kyiv
- GitHub: [@paracelsus12-crypto](https://github.com/paracelsus12-crypto)

Using Digital Twin ICU in teaching, research, or a product? I'd be glad to hear about it.

---

**Last Updated:** December 2026
**App Version:** 3.1
