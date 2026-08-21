## 🚀 Welcome to my profile!

I hold a Master's Degree in Physics and specialize in Data Engineering, MLOps, and Generative AI solutions. I focus on building reliable software with clean architectures, strict data validation, comprehensive testing, and infrastructure that runs the way it's designed to - including in the cloud.

### 🔬 Background
* **Master's Degree in Physics**: Strong foundations in mathematics, statistics, and data modeling. Co-authored an [arXiv research paper](https://arxiv.org/abs/2603.28879) on Quantum Machine Learning.
* **Self-Taught Engineering Foundations**: Built upon my academic Python foundation through independent study, expanding into software engineering principles, data warehousing, and cloud infrastructure.

### 🛠️ Tech Stack

* **Languages & Libraries:** Python: NumPy, Pandas, SQLAlchemy, Matplotlib.
* **Backend & Testing:** Pydantic, FastAPI, Pytest, Ruff.
* **Data Engineering:** PostgreSQL, SQLAlchemy, Alembic, dbt, DVC.
* **Machine Learning & MLOps:** scikit-learn, XGBoost, PyTorch, SHAP, MLflow, Logfire, Docker & Docker Compose, GitHub Actions.
* **Generative AI:** LangGraph, ChromaDB, RAG & LLM-as-a-Judge.
* **Cloud & Infrastructure:** AWS (RDS, ECS/Fargate, ALB, CloudFront, Lambda, Lambda@Edge, DynamoDB, EventBridge, SNS), Terraform.

---

### 📁 Featured Project

#### ⚡ [Enterprise Default Prediction & GenAI Assistant Pipeline](https://github.com/simonescrofana/credit-default-pipeline)
An end-to-end enterprise binary classification pipeline built on complex, multi-table imbalanced business data, designed to predict payment defaults - deployed live on AWS. **[Try it live →](https://d2inn8z0bg4agl.cloudfront.net/)**

* **Transactional Layer (OLTP):** Managed in a containerized environment using Docker & Docker Compose, a relational database PostgreSQL handled via SQLAlchemy, and database migrations with Alembic.
* **Data Warehouse Layer (OLAP):** Raw data transformation using dbt applying a Dimensional Fact Model (Star Schema) along with integrated Data Quality testing.
* **MLOps & Training Layer:** Automated data extraction, training of predictive models using scikit-learn, XGBoost, PyTorch, SHAP, full experiment tracking on MLflow, and continuous data/concept drift monitoring logic.
* **Validation & Logging Layer:** Strict input/output schema validation with Pydantic and application log monitoring via Logfire.
* **Generative AI Layer:** Integration of a stateful virtual assistant built with LangGraph, capable of querying a ChromaDB vector index and generating RAG-grounded answers validated with LLM-as-a-Judge metrics.
* **Cloud & Infrastructure Layer:** Deployed on AWS (RDS, ECS/Fargate, ALB, CloudFront, Lambda) provisioned entirely with Terraform. A wake-on-request/sleep-on-inactivity system (Lambda, Lambda@Edge, DynamoDB, EventBridge) keeps the deployment at zero idle cost, waking on the first visitor request.
* **CI/CD & UI:** Automation pipelines via GitHub Actions for running tests and building production artifacts. Interactive user interface developed with Streamlit.

📫 **Connect with me:** [LinkedIn](https://www.linkedin.com/in/simone-scrofana-623b2931b) | [simone.scrofana@gmail.com]
