# Hi, I'm Nourelhouda Louhichi 👋

### Software Engineering Student | AI & Machine Learning | LLMs | Full-Stack Development

I'm a Software Engineering student at **ISSAT Sousse, Tunisia**, passionate about building intelligent applications and reliable software systems.

My interests lie at the intersection of **Artificial Intelligence, Deep Learning, LLM-powered applications, Computer Vision, and Software Engineering**. I enjoy taking projects from experimentation and model evaluation to practical, interactive applications.

- 🎓 **Education:** Software Engineering — ISSAT Sousse, Tunisia
- 🤖 **AI & Research:** Machine Learning, Deep Learning, Computer Vision, LLM integration, and RAG
- 💻 **Development:** Python, backend systems, REST APIs, and full-stack applications
- 🧪 **Engineering practices:** Model evaluation, automated testing, reproducibility, and software reliability
- 🌍 **Languages:** Tunisian Arabic, French, and English
- 🚀 **Current goal:** Seeking a 4–6 month end-of-studies internship (PFE) in AI, LLMs, or Software Engineering for 2027
- 🔗 **LinkedIn:** [Connect with me](https://www.linkedin.com/in/nourelhouda-louhichi-736857283)

---

## 🚀 Featured Projects

### 🧬 Polyp Segmentation in Colonoscopy — Computer Vision

A deep learning research prototype developed as part of the third-year Software Engineering cycle at ISSAT Sousse, in collaboration with **Ranim Rtimi**.

The project investigates the generalization of three semantic segmentation architectures for colorectal polyp segmentation using **Kvasir-SEG** for training and multiple external datasets for evaluation.

**Key contributions and features**
- Trained and compared **SegFormer (MiT-B2), U-Net (ResNet-34), and U-Net++ (ResNet-34)**.
- Evaluated generalization on CVC-ClinicDB, CVC-ColonDB, and ETIS-Larib, datasets not used for training.
- Assessed segmentation quality using Dice, IoU, sensitivity, precision, and bootstrap confidence intervals.
- Built an interactive **Gradio application** for image segmentation, side-by-side model comparison, ground-truth visualization, and video segmentation.
- Exported models to ONNX and validated numerical consistency against PyTorch, with a maximum reported logit difference of approximately \(10^{-4}\).
- Supported inference with PyTorch or ONNX Runtime.

**ETIS-Larib external evaluation — 196 images**

| Model | Dice (95% CI) | IoU | FPS |
|---|---:|---:|---:|
| SegFormer-B2 | **0.738 (0.695–0.776)** | **0.649** | 58 |
| U-Net (ResNet-34) | 0.677 (0.628–0.726) | 0.608 | **92** |
| U-Net++ (ResNet-34) | 0.669 (0.618–0.716) | 0.590 | 48 |

*Key finding:* SegFormer achieved the strongest Dice and IoU scores on the external evaluation dataset, while U-Net offered the highest inference speed.

**Technologies:** Python · PyTorch · CUDA · SegFormer · U-Net · U-Net++ · ONNX · ONNX Runtime · Gradio · OpenCV · Albumentations · NumPy · FFmpeg · Jupyter · Google Colab

🎬 **Demo:** `app_demo_small.mp4`  
📊 **Detailed results:** `results/`  
📄 **License:** MIT

🔗 [View repository](https://github.com/NOUR479/polyp-seg-main)


*Research prototype for educational and research purposes only. Not a medical device; not intended for diagnosis or clinical use.*

---

### 🏥 Diabetes Readmission Prediction — Machine Learning

An end-to-end machine learning study investigating the prediction of 30-day hospital readmission among diabetic patients using **101,766 hospital encounters from 130 US hospitals**.

**Key features**
- Developed a leakage-aware evaluation workflow with patient-level splitting and cross-validated model selection.
- Explored probability calibration and bootstrap confidence intervals.
- Evaluated clinical usefulness using decision curve analysis.
- Investigated model explainability with SHAP and conducted subgroup fairness analysis.
- Included additional analyses for length-of-stay regression and K-Means patient segmentation.

**Technologies:** Python · scikit-learn · imbalanced-learn · SHAP · Pandas · Jupyter · Google Colab

🔗 [View repository](https://github.com/NOUR479/Projet-readmission-diabetiques-DataScience)

---

### 🛡️ CodeGuardian AI — AI-Assisted Code Analysis

An AI-powered Python debugging application using the Google Gemini API to help developers identify potential bugs and generate actionable corrections.

**Key features**
- Analyzes Python code and returns structured JSON diagnostics.
- Identifies potential issues and explains their causes.
- Generates suggested fixes and automated test cases.
- Executes configured tests to help validate proposed corrections.
- Provides an interactive Streamlit dashboard and JSON report export.

**Technologies:** Python · Google Gemini API · Streamlit · JSON · Automated Testing

🔗 [View repository](https://github.com/NOUR479/CodeGuardian)

---

### 📱 KidsCamp — Android Application

An Android application developed as part of a Software Engineering project, with a focus on mobile interface design and application functionality.

**Technologies:** Kotlin · Android Studio · XML Layouts

🔗 [View repository](https://github.com/NOUR479/KidsCamp)

---

### 🌐 Event Reservation API — Backend Development

A backend project focused on event reservation functionality, exploring API development and the organization of application services.

**Technologies:** PHP · REST API Concepts

🔗 [View repository](https://github.com/NOUR479/event-reservation-api)

---

### 🛍️ My-Shop — Full-Stack E-Commerce

A web application project focused on online shopping functionality, combining frontend development with backend services and relational data management.

**Technologies:** JavaScript · React · Node.js · PostgreSQL

🔗 [View repository](https://github.com/NOUR479/My-Shop)

---

## 🧰 Technical Skills

**Programming Languages**

Python · Java · Kotlin · JavaScript · TypeScript · PHP · C# · SQL

**Artificial Intelligence & Data Science**

Machine Learning · Deep Learning · Computer Vision · Semantic Segmentation · LLM Integration · RAG Fundamentals · Google Gemini API · scikit-learn · SHAP · Model Evaluation

**AI Application Development**

Structured LLM Outputs · Prompt Engineering · AI-Powered Applications · Model Inference · PyTorch · ONNX · ONNX Runtime

**Web & Backend Development**

React · Node.js · REST APIs · PHP · Streamlit · PostgreSQL · Full-Stack Development

**Mobile Development**

Android · Kotlin · Android Studio

**Tools & Engineering Practices**

Git · GitHub · Docker Fundamentals · Automated Testing · API Integration · Environment Variables · Jupyter · Google Colab · CUDA

---

## 📌 What I'm Working Toward

- Building practical AI applications that solve real-world problems.
- Exploring LLM-powered systems, retrieval-augmented generation (RAG), and AI-assisted development.
- Improving my understanding of deep learning architectures and reliable model evaluation.
- Developing software with an emphasis on maintainability, testing, reproducibility, and performance.
- Pursuing a PFE internship where I can contribute to challenging AI or Software Engineering projects.

---

## 🤝 Let's Connect

I'm always interested in connecting with software engineers, AI researchers, developers, and teams building useful and reliable technology.

- 💼 **LinkedIn:** [Nourelhouda Louhichi](https://www.linkedin.com/in/nourelhouda-louhichi-736857283)
- 🧑‍💻 **GitHub:** [NOUR479](https://github.com/NOUR479)

Thanks for visiting my profile! ⭐
