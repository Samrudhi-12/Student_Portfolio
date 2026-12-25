# Samrudhi Katariya | Project Portfolio

### Computer Engineering Graduate | AI & Machine Learning | Data Science

Welcome to my project portfolio! This repository showcases
my journey in Artificial Intelligence, Machine Learning,
Data Science, and Software Development through practical
projects focused on solving real-world problems.

My goal is to build intelligent, innovative, and
user-centric technology solutions that create meaningful impact.

---

## 🚀 Projects

### AI Tool Finder

**Project Status:** Live | Beta  
**Launch Date:** December 20, 2026

#### Project Overview

AI Tool Finder is an intelligent recommendation platform
designed to help individuals discover relevant AI tools
based on their specific tasks and real-world problems.

Unlike traditional AI tool directories, the platform
allows users to describe what they want to accomplish
in natural language and receive relevant AI tool
recommendations through similarity-based ranking.

#### Key Features

- Curated database of 200 AI tools
- Natural language-based search
- Task-based AI tool recommendations
- TF-IDF and cosine similarity ranking
- Category-based filtering
- Responsive and user-friendly interface
- Direct access to official AI tool websites
- Cloud-hosted web application

#### Technologies Used

- Python
- FastAPI
- Natural Language Processing (NLP)
- Scikit-learn
- HTML, CSS and JavaScript
- JSON
- Git and GitHub
- Render Cloud Hosting

#### Project Links

🌐 [Live Website](https://ai-tool-finder-o4zg.onrender.com)

💻 [GitHub Repository](https://github.com/Samrudhi-12/AI_Tool_Finder)

#### Future Enhancements

- Multi-problem understanding and recommendations
- Semantic search and improved recommendation accuracy
- Personalized AI solution plans
- Expanded AI tool database
- Enhanced privacy and security
- User feedback and tool comparisons


---

### TrueHire — Skills-First Career Development Platform

**Project Status:** In Development | v0.1 (Practice Assessment MVP)

#### Project Overview

TrueHire is a skills-first career platform designed to help
students and job seekers assess their technical abilities,
identify knowledge gaps, and work towards roles aligned
with their demonstrated skills rather than relying solely
on academic qualifications.

This new implementation is inspired by my university
project concept. The first version focuses on programming
practice and personalized learning recommendations.

#### Key Features (v0.1)

- Beginner assessments in Python, C and C++
- 21 curated practice questions, with five sampled per assessment
- Automated scoring and answer explanations
- Identification of topics that need improvement
- Rule-based learning resource recommendations
- Responsive web interface and automated API tests

#### Technologies Used

- Python and FastAPI
- HTML, CSS and JavaScript
- Rule-based scoring and recommendations
- Git and GitHub

#### Project Link

💻 [GitHub Repository](https://github.com/Samrudhi-12/TrueHire)

*Currently tested locally; public deployment is planned for a later version.*

#### Future Enhancements

- User registration, authentication and personal dashboards
- Skill profiles and persistent assessment history
- Additional skills, difficulty levels and validated AI-generated questions
- Skill-based job matching and career opportunities
- Employer profiles and job application workflows

The current practice scores are for learning, not hiring decisions or proof of job readiness.

---

### Machine Failure Prediction — Predictive Maintenance

**Project Status:** Completed | Educational ML Project

#### Project Overview

An end-to-end supervised machine learning study that uses industrial operating
measurements to classify records associated with machine failure. The project uses
the synthetic AI4I 2020 Predictive Maintenance dataset (10,000 records) to explore
class imbalance, model evaluation and interpretation.

#### Key Features

- Exploratory data analysis and visualizations
- Leakage-safe preprocessing and a stratified train/test split
- Five-fold cross-validation and comparison of Logistic Regression, Decision Tree and Random Forest with a majority-class baseline
- Confusion matrix, precision-recall analysis and permutation importance
- Reproducible Jupyter Notebook with executed cells, dataset and evaluation results

#### Results

Random Forest was selected by training cross-validation F1 and achieved 97.95%
accuracy and 0.667 F1 on the held-out test set. It detected 41 of 68 failure
records, illustrating why recall and precision matter alongside accuracy.
This is an educational model trained on synthetic data, not a production
maintenance or safety system.

#### Technologies Used

- Python, Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- JupyterLab and GitHub

#### Project Links

💻 [GitHub Repository](https://github.com/Samrudhi-12/Machine_Failure_Prediction)

📓 [Executed Jupyter Notebook](https://github.com/Samrudhi-12/Machine_Failure_Prediction/blob/main/Machine_Failure_Prediction.ipynb)

*Runs locally; no website deployment required.*

---

### Customer Segmentation — Unsupervised Machine Learning

**Project Status:** Completed | Educational ML Project

#### Project Overview

An end-to-end business analytics study using the UCI Wholesale Customers dataset
to identify spending patterns across 440 customers. The project compares clustering
algorithms and translates segment profiles into testable business recommendations.

#### Key Features

- Exploratory analysis, log transformation and feature standardization
- K-Means and Ward hierarchical clustering across 2–8 clusters
- Silhouette, Davies–Bouldin and elbow diagnostics
- Dendrograms, PCA visualization and resampling-based cluster stability
- Interpretable spending profiles and proposed category-focused business experiments

#### Results

K-Means with two clusters achieved the highest evaluated silhouette score (0.290).
The selected groups contain 252 and 188 customers. Median resampling adjusted Rand
index was 0.973, while the modest silhouette shows that the groups overlap.
These are exploratory patterns, not validated marketing outcomes.

#### Technologies Used

- Python, Pandas and NumPy
- Scikit-learn, SciPy
- Matplotlib and Seaborn
- JupyterLab and GitHub

#### Project Links

💻 [GitHub Repository](https://github.com/Samrudhi-12/CustomerSegmentation)

📓 [Executed Jupyter Notebook](https://github.com/Samrudhi-12/CustomerSegmentation/blob/main/Customer_Segmentation.ipynb)

*Runs locally; no website deployment required.*

---

### Client Intelligence & Workflow Automation — Internship Demo

**Project Status:** Local Demo | Internship-Inspired Independent Prototype

#### Project Overview

This independent CRM demonstration is inspired by my internship and Technical
Associate experience at LiftUp Technologies. It explores how a service-oriented
business can organize client relationships, manage opportunities and automate
routine follow-ups using a relational data model and transparent business rules.

This is a separate portfolio demonstration using original code and fictional
client records, not LiftUp Technologies' official software or internal project.
No employer-owned source code or confidential client information is included.

#### Key Features

- Client and contact management with a relational SQLite database
- Kanban pipeline with validated opportunity lifecycle transitions
- Rule-based follow-up generation and task dependency enforcement
- Dashboard for pipeline value, client records and pending or overdue tasks
- Activity history, database schema and entity-relationship documentation
- FastAPI REST endpoints and seven passing backend integration tests

#### Technologies Used

- Python and FastAPI
- SQLite and SQL
- HTML, CSS and JavaScript
- REST APIs, relational database design and GitHub

#### Project Links

💻 [GitHub Repository](https://github.com/Samrudhi-12/Client_Intelligence_Workflow_Automation)

📄 [Relational Data Model](https://github.com/Samrudhi-12/Client_Intelligence_Workflow_Automation/blob/main/docs/data-model.md)

*Local demonstration only; not a production system or a deployed application.
Workflow automation is rule-based, not AI-generated.*

---

### Customer Support Ticket Classification — NLP

**Project Status:** Completed | Educational NLP Project

#### Project Overview

A supervised natural language processing project that classifies fictional
customer support messages into five business categories: payments, delivery,
refunds and returns, technical issues, and account support. The study uses
225 synthetic English messages across 75 issue families in an Indian
e-commerce context.

#### Key Features

- Word and character TF-IDF feature extraction
- Group-aware train/test split and four-fold cross-validation
- Comparison of a majority-class baseline, Naive Bayes and Logistic Regression
- Confusion matrix, error analysis and an illustrative manual review threshold
- Executed Jupyter Notebook, command-line classifier and four automated tests

#### Results

Logistic Regression achieved 95.56% accuracy (43 of 45) and 0.955 macro F1
on the held-out synthetic benchmark. These results are educational and do
not establish accuracy on real customer messages.

#### Technologies Used

- Python, Pandas and Scikit-learn
- Natural Language Processing and TF-IDF
- Matplotlib, JupyterLab and GitHub

#### Project Links

💻 [GitHub Repository](https://github.com/Samrudhi-12/Customer_Support_Ticket_Classification)

📓 [Executed Jupyter Notebook](https://github.com/Samrudhi-12/Customer_Support_Ticket_Classification/blob/main/Customer_Support_Ticket_Classification.ipynb)

*Runs locally; no website deployment required.*

---

### Intelligent Resume Parser & Skill Extraction — Internship Demo

**Project Status:** Local Demo | Internship-Inspired Independent Prototype

#### Project Overview

This independent portfolio demonstration is inspired by my internship and
Technical Associate experience at LiftUp Technologies. It explores how NLP
and document processing can convert resumes into structured information
for human review.

The project uses original code and fictional Indian resume samples. It is
not LiftUp Technologies' official software or an internal implementation,
and contains no employer-owned code or confidential data.

#### Key Features

- Text-based PDF, DOCX, TXT and pasted-text processing
- Rule-based matching of 54 canonical skills and their aliases
- Extraction of explicitly labelled education, experience, projects and certifications
- Matched skill evidence and contextual review flags
- Local browser interface, downloadable JSON and nine passing automated test groups

#### Technologies Used

- Python, FastAPI, pypdf and python-docx
- Rule-based NLP, regular expressions and document processing
- HTML, CSS, JavaScript and GitHub

#### Project Link

💻 [GitHub Repository](https://github.com/Samrudhi-12/Intelligent_Resume_Parser)

*Local demonstration only. Skill matching is rule-based and does not assess
proficiency, rank candidates or make hiring decisions.*

---

### Handwritten Digit Recognition — Computer Vision

**Project Status:** Completed | Educational Computer Vision Project

#### Project Overview

A comparative image classification study using the built-in Optical Recognition
of Handwritten Digits dataset. The project uses 1,797 labelled 8×8 grayscale
images to classify digits 0–9 and investigate how image noise and translation
affect model performance.

#### Key Features

- Image normalization and flattening into 64 pixel features
- Stratified train, validation and held-out test splits
- Comparison of a majority baseline, Logistic Regression, RBF SVM and a two-hidden-layer neural network (MLP)
- Neural-network learning curves, per-class metrics, confusion matrix and error analysis
- Exploratory data augmentation and robustness evaluation
- Executed Jupyter Notebook, command-line demonstration and seven passing automated tests

#### Results

RBF SVM was selected by validation macro F1 and achieved 99.44% accuracy
(358 of 360) on the original held-out images. An exploratory translation
augmentation experiment improved accuracy on right-shifted images from
53.61% to 99.72%. These scores apply to the small preprocessed dataset;
the augmentation comparison reuses the held-out images and requires
independent confirmation. This is not a production OCR system.

#### Technologies Used

- Python, Pandas and NumPy
- Scikit-learn, Support Vector Machines and feedforward neural networks
- Matplotlib, JupyterLab and GitHub

#### Project Links

💻 [GitHub Repository](https://github.com/Samrudhi-12/Handwritten_Digit_Recognition)

📓 [Executed Jupyter Notebook](https://github.com/Samrudhi-12/Handwritten_Digit_Recognition/blob/main/Handwritten_Digit_Recognition.ipynb)

*Runs locally; no website deployment required. The neural network is an MLP, not a CNN.*

---

### AI Pathfinding & Autonomous Navigation — Classical AI

**Project Status:** Completed | Educational AI Planning Project

#### Project Overview

A graph-search simulation of a fictional warehouse robot navigating a
two-dimensional grid with obstacles and weighted movement costs. It explores
the difference between shortest-distance and minimum-cost routes through
four search algorithms implemented from scratch.

#### Key Features

- Breadth-First Search, Dijkstra, Greedy Best-First Search and A* with a Manhattan-distance heuristic
- Weighted terrain, obstacle handling and unreachable-goal detection
- Visual comparison of routes and explored states
- Reproducible benchmark across 22 designed and randomly generated layouts
- Path cost, steps, state expansions and median execution-time comparison
- Executed Jupyter Notebook, configurable layouts, command-line demo and eight passing automated test groups

#### Results

All four algorithms found routes on the 18 reachable maps and identified
the four unreachable maps. A* and Dijkstra achieved minimum weighted cost
on all 18 reachable maps; A* expanded fewer nodes than Dijkstra on all of
those maps in this benchmark. On the weighted shortcut example, BFS found
an eight-step route costing 57 units while A* found a ten-step route
costing only 10 units. Results are specific to the fictional layouts.

#### Technologies Used

- Python, NumPy and Pandas
- Graph algorithms, queues, priority queues and heuristic search
- Matplotlib, JupyterLab and GitHub

#### Project Links

💻 [GitHub Repository](https://github.com/Samrudhi-12/AI_Pathfinding_Autonomous_Navigation)

📓 [Executed Jupyter Notebook](https://github.com/Samrudhi-12/AI_Pathfinding_Autonomous_Navigation/blob/main/AI_Pathfinding_Autonomous_Navigation.ipynb)

*Local educational grid simulation; not a trained ML model, real robot controller or production navigation system.*

---

### Indian Air Quality Forecasting — Time-Series Machine Learning

**Project Status:** Local Interactive Research Prototype

#### Project Overview

A reproducible one-day-ahead AQI forecasting study using 10,859 historical
city-day records across Ahmedabad, Bengaluru, Chennai, Delhi, Kolkata and
Mumbai. The local explorer lets users compare historical predictions against
observed AQI or enter seven preceding daily readings for an experimental scenario.

#### Key Features

- Calendar-aligned lag and rolling-statistic feature engineering
- Chronological training, validation and held-out testing
- Ridge Regression and Random Forest compared with a persistence baseline
- Local FastAPI interface with city/date selection and user-defined AQI inputs
- Per-city evaluation, executed Jupyter Notebook and ten passing automated tests

#### Results

Random Forest was selected on validation city-macro MAE. On the historical
held-out period, it achieved MAE 26.46 compared with 25.87 for the previous-day
baseline, while improving RMSE (61.71 versus 64.65). The study does not establish
that the more complex model is better for typical forecast error. Historical
scenario estimates are not validated live air-quality forecasts or health advice.

#### Technologies Used

- Python, Pandas, NumPy and Scikit-learn
- Matplotlib, JupyterLab, FastAPI, HTML, CSS and JavaScript
- Time-series forecasting, feature engineering and GitHub

#### Project Links

💻 [GitHub Repository](https://github.com/Samrudhi-12/Indian_Air_Quality_Forecasting)

📓 [Executed Jupyter Notebook](https://github.com/Samrudhi-12/Indian_Air_Quality_Forecasting/blob/main/Indian_Air_Quality_Forecasting.ipynb)

*Local interactive research prototype. Backend and input validation tested;
browser interface requires local verification.*

---

### Human Activity Recognition — Sensor-Based Machine Learning

**Project Status:** Local Interactive Machine Learning Prototype

#### Project Overview

A smartphone accelerometer classification project using a compact subset of
the real UCI HAPT dataset. It recognizes six activities using 28 statistical
features extracted from 2,748 sensor windows across 30 anonymized participants.
Users can load the bundled example or upload compatible sensor CSV recordings
and export an estimated activity timeline.

#### Key Features

- Three-axis acceleration processing and 128-sample, non-overlapping windows
- Participant-separated development and held-out sets; five-fold GroupKFold
- Logistic Regression, Random Forest, RBF SVM and majority baseline comparison
- Interactive CSV analysis, activity summaries and downloadable timelines
- Confusion matrix, per-class and per-participant metrics, executed Jupyter
  Notebook and ten passing automated tests

#### Results

Logistic Regression was selected by grouped validation macro F1 and achieved
90.10% accuracy and 0.9001 macro F1 across 788 held-out windows from nine
participants. The local backend correctly processed genuine example recordings
of standing, walking and lying. The model is evaluated within a controlled
dataset; generalization to other devices, placements or settings is unverified.

#### Technologies Used

- Python, NumPy, Pandas and Scikit-learn
- Sensor feature engineering and supervised classification
- FastAPI, HTML, CSS, JavaScript, Matplotlib and JupyterLab
- Git and GitHub

#### Project Links

💻 [GitHub Repository](https://github.com/Samrudhi-12/Human_Activity_Recognition)

📓 [Executed Jupyter Notebook](https://github.com/Samrudhi-12/Human_Activity_Recognition/blob/main/Human_Activity_Recognition.ipynb)

*Local prototype. Backend and file validation tested; browser interface requires
local verification. Not a medical, fitness or fall-detection system.*

---

## 📌 Areas of Interest

- Artificial Intelligence and Machine Learning
- Natural Language Processing
- Data Science and Analytics
- Generative AI
- Intelligent Recommendation Systems
- Real-World Problem Solving

---

## 📫 Connect With Me

[GitHub Profile](https://github.com/Samrudhi-12)

---

*Continuously learning, building, and creating
technology with purpose.*
