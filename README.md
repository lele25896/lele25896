## Gabriele Giacometti

Machine Learning Engineer · PhD candidate in Theoretical Physics (University of Catania).
I build ML systems and take them to production — not just to a notebook.

Available immediately · remote or Catania area · [portfolio](https://lele25896.github.io) ·
[LinkedIn](https://www.linkedin.com/in/giacomettigabriele) · gabriele.giacometti2@gmail.com

### Projects

| Project | What it does | Result | Stack |
|---|---|---|---|
| [Agentic RAG on AWS](https://github.com/lele25896/agentic-rag-aws) | LangGraph agent over research papers, with human-in-the-loop approval and an MCP server | Task success **87% (ReAct) / 90% (plan-and-execute)** on 30 tasks; plan-and-execute costs ~2x | LangGraph, MCP, Amazon Bedrock, Lambda, DynamoDB, Terraform |
| [MLOps Continuous Training](https://github.com/lele25896/mlops-continuous-training) | Closed-loop retraining for energy-load forecasting | Drift-triggered retraining, champion/challenger promotion, rollback without redeploy | MLflow, Evidently, XGBoost, Cloud Run, Terraform, GitHub Actions |
| [Fraud Detection API](https://github.com/lele25896/Credit-Card-Fraud-Detection-with-Autoencoders) | Unsupervised anomaly detection served as a REST API | Fraud-class F1 **0.56 → 0.81**, deployed on Cloud Run with CI/CD + IaC | PyTorch, FastAPI, Docker, GCP, GitHub Actions, Terraform |
| [Energy Consumption Forecasting](https://github.com/lele25896/Energy-Consumption-Forecasting) | 4-model benchmark under a realistic 672h autoregressive rollout | **MAE 983 MW / MAPE 6.40%**; LSTM exposure bias diagnosed and error halved | XGBoost, Prophet, LSTM, PatchTST, Streamlit |
| [Local RAG Assistant](https://github.com/lele25896/langchain-rag-assistant) | Fully local RAG over scientific PDFs, zero external API cost | RAGAS faithfulness **0.75**, answer relevancy **0.77** | LangChain LCEL, ChromaDB, Ollama, RAGAS |
| [News Category Classifier](https://github.com/lele25896/news-category-classifier) | DistilBERT fine-tuned over ~210k articles, 10 classes | Macro F1 **0.842** (+9.5pp vs TF-IDF baseline) | PyTorch, HuggingFace, Gradio |

### Stack

Python · SQL · PyTorch · scikit-learn · XGBoost · HuggingFace · LangChain · FastAPI · Docker ·
GCP (Cloud Run, Artifact Registry) · Terraform · GitHub Actions · MLflow · Pandas / NumPy / SciPy

### Research

3 peer-reviewed papers in theoretical physics (Physical Review D, arXiv) — listed on the
[portfolio](https://lele25896.github.io).
