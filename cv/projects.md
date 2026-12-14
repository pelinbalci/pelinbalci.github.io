# Projects
# Each ## starts a project. Prefix kind with Work · for professional projects.
# Keep metadata directly below the title. Omit link and url for private work.

## OpenModelKit
kind: Model selection
stack: Hugging Face · Open-weight LLMs
link: Explore the shortlist
url: https://openmodelkit.netlify.app/

I narrowed 500 Hugging Face repositories to 39 candidates using task, language, license and adoption criteria. I then defined how to compare tool calling, structured output, latency and deployment requirements.

## Small language model fine-tuning and quantization
kind: Model training
stack: Qwen2.5 · Phi-4-mini · DeepSeek-R1-Distill · GGUF
link: View on GitHub
url: https://github.com/pelinbalci/SLM-FineTune

I ran supervised fine-tuning experiments on models ranging from 0.5B to 7B parameters. I documented the steps from training to quantization so others could reproduce the workflow.

## Distributed training on two GPUs
kind: ML systems
stack: PyTorch Lightning · DeepSpeed ZeRO-2 · NVIDIA L4

I explored how to split training across two L4 GPUs using ZeRO-2 to partition gradients and optimizer states.

## Pathology report quality checker
kind: Clinical NLP · ECDP 2026
stack: Claude Skills · Mistral 7B · Ollama
link: Try the demo
url: https://huggingface.co/spaces/patolojiai/pathology-report-checker-skill

I built a reusable skill for checking the quality of pathology reports and tested local inference with Mistral 7B for privacy-sensitive settings. I presented the work at ECDP 2026.

[Project website](https://reportskill.patoloji.dev/) · [Source code](https://github.com/patolojiAI/pathology-report-checker-skill)

## Information extraction from pathology reports
kind: Clinical NLP · ECDP 2024
stack: BERT · Named entity recognition · GPT
link: View the research
url: https://drive.google.com/file/d/1l9rPr03DtO9mIvyQzE9H3jETMRFoNfcw/view

We compared BERT-based named entity recognition with GPT-based extraction to turn semi-structured pathology reports into structured clinical data. We presented the results as a poster at ECDP 2024.

## Expli
kind: Interactive app
stack: Multimodal AI
link: Try Expli
url: https://expli.netlify.app/

I built an assistant that explains text, images and audio in different ways depending on how the reader prefers to learn.

## Movie recommendation
kind: Interactive app
stack: Python · Streamlit · Collaborative filtering
link: Try the recommender
url: https://pelinbalci-movierecommendation.streamlit.app/

I used collaborative filtering to recommend films based on patterns in viewers’ preferences. I deployed the recommender as an interactive Streamlit app.

## Pelin Notes Chat
kind: Retrieval-augmented generation
stack: Sentence Transformers · Groq · Gradio · GitHub Actions
link: Chat with my notes
url: https://huggingface.co/spaces/pelinbalci/pelin-notes-chat

I built a chatbot that retrieves relevant passages from my technical notes to answer questions. GitHub Actions automates deployment to Hugging Face Spaces.

## Tiny AI World
kind: Knowledge visualization
stack: D3.js · Python · GitHub Pages
link: View on GitHub
url: https://github.com/pelinbalci/pelinbalci.github.io

I turned my Markdown notes into an interactive knowledge graph. Readers can follow connections between topics and explore related notes.

## Occupancy detection on a microcontroller
kind: TinyML
stack: TensorFlow Lite · Neuton AI
link: View on GitHub
url: https://github.com/pelinbalci/Tinyml_Occupancy_Detection

I compared two approaches to running an occupancy classifier on a microcontroller.

## Audio classification
kind: TinyML
stack: Edge Impulse
link: Read the walkthrough
url: https://pelinbalci.com/tinyml/2022/01/17/Audio-Classifier.html

I built an embedded audio classifier and documented the training workflow in Edge Impulse.

## Motion classification
kind: TinyML
stack: Edge Impulse
link: Read the walkthrough
url: https://pelinbalci.com/tinyml/2022/01/01/Motion-Classifier.html

I trained a classifier to recognize motion patterns from sensor data and documented the steps in Edge Impulse.

## EasyOCR
kind: Interactive app
stack: EasyOCR · Hugging Face Spaces
link: Extract text
url: https://huggingface.co/spaces/pelinbalci/easyocr

I built a demo that extracts text from images using optical character recognition.

## Language detection
kind: Interactive app
stack: NLP · Hugging Face Spaces
link: Try the detector
url: https://huggingface.co/spaces/pelinbalci/LanguageDetection

I deployed a small app that identifies the language of a text sample.

## Visual recognition with convolutional neural networks
kind: Coursework
stack: Stanford CS231n
link: View on GitHub
url: https://github.com/pelinbalci/Standford_CS231n

I collected my coursework on convolutional neural networks for image recognition in a public repository.

## Brabant Water demand prediction
kind: Data challenge
stack: Forecasting · JADS
link: Visit JADS
url: https://www.jads.nl/

My water demand forecasting entry earned third prize at the 7th JADS Data Challenge Week in 2019.

## Fire station locations in Ankara
kind: MSc research
stack: Facility location · Mathematical optimization
link: Read the thesis
url: http://repository.bilkent.edu.tr/handle/11693/16920

I compared Ankara’s existing fire station locations with sites selected by an optimization model. I presented the research at the International IIE Conference in 2013.

## Multi-agent assistant for AI project discovery
kind: Work · Arçelik Global
stack: AWS ECS · Amazon Neptune · Qdrant · FastAPI

I designed and deployed an assistant for technical teams across 13 countries. A supervisor routes questions to agents that search project records, retrieve images and help engineers explore new ideas. A validation step checks graph answers and triggers fallback retrieval when needed.

## Language model evaluation and monitoring
kind: Work · Arçelik Global
stack: Langfuse · Knowledge graphs · Load testing

I built a 500-question benchmark to compare open-weight and proprietary models on graph query execution and answer validation. I traced failures and measured latency under concurrent requests.

## Energy optimization for industrial HVAC
kind: Work · SabancıDx
stack: Reinforcement learning

I designed a training environment, reward function and policy training pipeline to explore how an air handling unit could use less energy.

## Product matching for automated web tests
kind: Work · SabancıDx
stack: GPT · OCR

I combined OCR and language models to extract product attributes from unstructured content and identify similar products for automated tests.

## Graduation speech preparation
kind: Work · SabancıDx
stack: Azure OpenAI

I developed a GPT workflow that helped compile material for Güler Sabancı’s 2023 Sabancı University graduation speech.

## Delivery simulation and driver scheduling
kind: Work · SabancıDx
stack: Python · SimPy · Gurobi · SQL

I simulated order assignment and delivery times for a fast-food chain. I estimated hourly driver needs and optimized full-time and part-time shifts to match them. I tested the schedules in simulation before a live trial.

## Day-ahead electricity imbalance forecasting
kind: Work · SabancıDx
stack: PyTorch · Databricks · SQL · Power BI

I used public EPİAŞ data to predict the direction of electricity system imbalance for each hour of the next day. The pipeline retrained weekly and emailed forecasts to the customer automatically.

## Reducing production breakage risk
kind: Work · SabancıDx
stack: XGBoost · Linear models · MLOps

I modeled breakage risk and recommended process settings that minimized predicted risk. I also set up scheduled retraining for the models.

## Retail demand forecasting
kind: Work · SabancıDx
stack: Time series · Production ML

I developed a retail demand forecasting model and took it into production.

## Office air quality monitoring
kind: Work · SabancıDx
stack: IoT · Python · Power BI · TinyML

I validated sensor readings, monitored office air quality and evaluated options for running models on the device.

## Digital advertising experiments
kind: Work · Adphorus / Sojern
stack: A/B testing · Facebook API · Python · SQL

I designed sampling plans and statistical tests for advertising campaigns and automated reporting on algorithm performance.

## Power generation planning
kind: Work · Enerjisa Trading
stack: Mathematical optimization · Simulation

I worked with the IT team to build a tool for comparing long-term power generation plans across scenarios.

## Commodity portfolio risk and pricing
kind: Work · Enerjisa Sales
stack: Mark-to-market valuation · Demand analysis

I helped design mark-to-market reporting and analyzed customer demand, market risk and currency exposure to support pricing and hedging decisions.

## Workforce planning for software projects
kind: Work · MilSOFT
stack: Statistical analysis · Project management

I used statistical analysis to support staffing plans and tracked risks and schedules for software projects.
