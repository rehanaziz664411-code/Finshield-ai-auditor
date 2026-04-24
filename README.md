# ⚖️ FinShield AI | Professional Audit Dashboard

FinShield AI is an enterprise-level financial intelligence tool that leverages Natural Language Processing (NLP) to perform deep-scans on financial news and reports to identify potential fraudulent activity.

## 🚀 System Capabilities
* **Pattern Recognition:** Detects linguistic triggers associated with tax evasion, unauthorized transfers, and accounting fraud.
* **Overfitting Protection:** Implements constrained Random Forest depth and sublinear TF scaling to ensure reliability on unseen data.
* **Real-time Inference:** Integrated with an executive-themed Streamlit dashboard for instant risk assessment.

## 🛠️ Technical Implementation
* **Pipeline:** Scikit-Learn `Pipeline` for seamless feature extraction and classification.
* **Vectorization:** TF-IDF with N-gram range (1,3) to capture context beyond single words.
* **Model:** Random Forest Classifier (200 Estimators) with cost-complexity pruning.

## 📊 Performance
* **Accuracy:** 79.20%
* **Deployment:** Streamlit Cloud / Enterprise Security Protocol

## 🔧 Installation
```bash
git clone [https://github.com/YOUR_USERNAME/finshield-ai.git](https://github.com/YOUR_USERNAME/finshield-ai.git)
pip install -r requirements.txt
streamlit run app.py
