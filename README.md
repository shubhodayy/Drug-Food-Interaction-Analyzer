# 🧬 FOOD × DRUG MOLECULAR INTELLIGENCE
### Precision Intelligence for Food and Drug Interactions

> Predicting clinically relevant interactions between pharmaceuticals, dietary compounds, metabolic enzymes, and molecular pathways using computational biology, RDKit 3D force-fields, XGBoost classification, and SHAP explainability.

---

## 🌟 Platform Highlights

- **⚡ Precision Pairwise Inference**: Evaluates interactions between prescription pharmaceuticals (e.g. *Simvastatin*, *Warfarin*, *Metformin*, *Atorvastatin*, *Amlodipine*) and whole foods or dietary bioactives (e.g. *Grapefruit / Naringin*, *Curcumin*, *Quercetin*, *Vitamin K*, *St. John's Wort*).
- **🔬 Real 3D Molecular Conformations**: Interactive dual **3Dmol.js** viewers rendering 3D Cartesian coordinates generated via **RDKit MMFF94** force-field optimization with zoom, rotate, pan, surface toggling, and style customization (stick, sphere, line).
- **🧬 Comprehensive CYP450 Isoenzyme Profiling**: Analyzes metabolic clearance bottlenecks across **CYP1A2**, **CYP2C9**, **CYP2C19**, **CYP2D6**, and **CYP3A4** (Drug substrate, Food inhibitor, Food inducer, Metabolic clash detection).
- **📊 SHAP (Shapley Additive Explanations)**: Local feature attribution bar chart demonstrating positive and negative contributions from molecular weight, lipophilicity (LogP), topological polar surface area (TPSA), hydrogen bond donors/acceptors, and Morgan circular fingerprints.
- **📈 Empirical ML Evaluation**: Real empirical performance metrics from the pairwise interaction model:
  - **Accuracy**: 98.65%
  - **F1-Score (Macro)**: 98.61%
  - **ROC-AUC (One-vs-Rest)**: 0.9984
  - **5-Fold Cross-Validation**: 95.53% (± 1.16%)
- **🗄️ Full-Stack Modular Architecture**:
  - **Backend**: FastAPI with modular structure (`app/core`, `app/database`, `app/models`, `app/schemas`, `app/services`, `app/api`).
  - **Frontend**: React 19, TypeScript, Vite, Tailwind CSS, Recharts, Lucide Icons, and 3Dmol.js.
  - **Database**: 12 relational models supporting both SQLite (zero-config local) and PostgreSQL.
  - **ML Ingestion Pipeline**: Scalable 1,000,000-record stream processing pipeline with dataset versioning in `ml/preprocessing/pipeline_1m.py`.
- **🔐 Researcher Authentication & History**:
  - JWT authentication with secure password hashing.
  - History drawer logging previous analyses with View, Delete, and JSON export.
- **📄 Instant Reports**: Structured JSON export, printable report view, and clipboard formatting.

---

## 🏗️ Architecture

```text
food-drug-intelligence/
├── backend/
│   ├── app/
│   │   ├── api/             # API routes: interactions, drugs, foods, auth, history
│   │   ├── core/            # Configuration and security (JWT, hashing)
│   │   ├── database/        # SQLAlchemy engine and session
│   │   ├── models/          # 12 SQLAlchemy ORM tables
│   │   ├── schemas/         # Pydantic validation schemas
│   │   ├── services/        # RDKit molecular service, CYP service, ML service
│   │   └── main.py          # FastAPI application factory & database seeds
│   ├── main.py              # Entry point runner
│   ├── requirements.txt     # Python dependencies
│   ├── Dockerfile           # Backend container definition
│   └── 03_external_test_set.csv
├── frontend/
│   ├── src/
│   │   ├── components/      # MoleculeViewer (3Dmol.js), AuthModal, HistoryDrawer, JsonViewerModal
│   │   ├── pages/           # HomePage, AnalyzePage
│   │   ├── services/        # API and authentication services
│   │   ├── types/           # TypeScript interfaces
│   │   └── utils/           # Scientific constants and color palettes
│   ├── Dockerfile           # Multi-stage production Nginx container
│   └── package.json
├── ml/
│   ├── preprocessing/       # Scalable 1,000,000-record dataset ingestion pipeline
│   ├── features/            # RDKit descriptor & Morgan fingerprint extractor
│   ├── training/            # XGBoost multi-class training script
│   ├── evaluation/          # Empirical metrics (accuracy, F1, ROC-AUC, confusion matrix)
│   └── explainability/      # SHAP TreeExplainer module
├── database/
│   └── init.sql             # PostgreSQL schema DDL
├── docker-compose.yml       # Multi-service container orchestration
└── .env.example             # Documented environment variables
```

---

## 🚀 Quick Start (Local Development)

### 1. Backend

```bash
cd backend
# Run server using Python
python -m uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```
API Documentation available at: `http://127.0.0.1:8000/docs`

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```
Web application available at: `http://localhost:3000/`

---

## 🐳 Docker Deployment

To launch Frontend, Backend, and PostgreSQL database simultaneously:

```bash
docker compose up --build
```

- **Web Frontend**: `http://localhost:3000`
- **FastAPI Backend**: `http://localhost:8000`
- **PostgreSQL Database**: `localhost:5432`

---

## 📊 Model Training & Evaluation

To re-train the pairwise model and output empirical evaluation metrics:

```bash
# Train XGBoost Classifier
python ml/training/train_model.py

# Run Complete Empirical Evaluation
python ml/evaluation/evaluate_model.py
```

---

## ⚖️ Scientific & Medical Disclaimer

> **This platform is intended for research and educational purposes only and is not a substitute for professional medical advice. Interaction results should be verified using authoritative clinical sources and a qualified healthcare professional. Do not start, stop, or modify prescription drug regimens based solely on computational predictions.**


## Documentation

Improved project documentation as part of collaborative development.

---

## Project Objectives

- To provide information about possible drug-food interactions.
- To help users understand potential interaction risks.
- To present interaction predictions in an easy-to-understand format.

## Key Features

- Drug and food interaction analysis.
- Prediction results with risk information.
- User-friendly interface.
- Detailed interaction explanations.

## Project Workflow

1. User enters the required drug and food information.
2. The system processes the input.
3. The prediction model analyzes possible interactions.
4. Results are displayed to the user.

## Future Enhancements

- Improve prediction accuracy.
- Add more drug and food interaction datasets.
- Improve the user interface.
- Provide detailed research references.

## Contribution

This project is developed collaboratively. Contributions and improvements to the documentation and application are welcome.

Contributed to improving project documentation.


## Project Features

The Drug-Food Interaction Analyzer is designed to explore potential interactions between medicines and food ingredients.

### 1. Drug Information
- Provides information about selected medicines.
- Helps users explore drug-related details.
- Organizes medicine information for easier understanding.

### 2. Food Information
- Allows users to explore different food ingredients.
- Supports food-related interaction analysis.
- Helps identify ingredients that may require further investigation.

### 3. Interaction Prediction
- Uses machine learning techniques to analyze drug-food combinations.
- Presents predicted interaction results.
- Helps users understand potential relationships between medicines and food.

### 4. Model Evaluation
- Supports evaluation of machine learning models.
- Uses performance metrics to understand prediction quality.
- Helps identify areas for future model improvement.

### 5. Explainability
- Aims to make prediction results easier to understand.
- Uses explainability techniques to explore important prediction features.
- Helps users interpret model outputs.

## Project Workflow

1. Collect and prepare the required dataset.
2. Clean and preprocess the input data.
3. Extract relevant features.
4. Train the machine learning model.
5. Evaluate model performance.
6. Generate predictions for selected inputs.
7. Present the results through the application interface.

## Technologies Used

- Python for backend development and machine learning.
- FastAPI for API development.
- React for frontend development.
- JavaScript for frontend functionality.
- Pandas and NumPy for data processing.
- Scikit-learn and XGBoost for machine learning.
- SHAP for model explainability.
- Docker for application containerization.

## Future Improvements

- Improve prediction performance using better datasets.
- Add more drug and food combinations.
- Improve the presentation of prediction results.
- Add more detailed explanations for model outputs.
- Expand testing and evaluation.
- Improve the overall user interface.

## Limitations

- Predictions depend on the quality and availability of training data.
- Model outputs may not represent confirmed clinical interactions.
- Some drug-food combinations may have limited available evidence.
- Results should be verified using reliable medical references.

## Medical Disclaimer

This project is intended for research and educational purposes only. It is not a substitute for professional medical advice. Users should consult qualified healthcare professionals before making medication or dietary decisions based on interaction information.Installation and Setup

Follow these steps to run the Drug-Food Interaction Analyzer locally.

Prerequisites

Make sure the following tools are installed:

- Python
- Node.js and npm
- Git
- Docker (optional)

Clone the Repository

git clone https://github.com/shubhodayy/Drug-Food-Interaction-Analyzer.git
cd Drug-Food-Interaction-Analyzer

Backend Setup

1. Navigate to the backend directory.
2. Create a Python virtual environment.
3. Install the required dependencies.
4. Start the FastAPI server.

Example:

python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

Frontend Setup

1. Navigate to the frontend directory.
2. Install the required packages.
3. Start the development server.

npm install
npm run dev

Running with Docker

If Docker configuration is available, the application can also be started using Docker Compose.

docker compose up --build

Testing and Validation

Testing is an important part of the development process.

- Verify that the backend starts successfully.
- Check whether the frontend connects to the backend.
- Test different drug and food combinations.
- Verify that API responses are returned correctly.
- Check how the application handles invalid or missing inputs.
- Review prediction outputs and model evaluation results.

Conclusion

The Drug-Food Interaction Analyzer combines web development and machine learning to explore potential drug-food interactions. The project provides a foundation for further improvements in data quality, model evaluation, explainability, and application usability.


