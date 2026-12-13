# Shared project catalog — edit here, then run python generate-cv-data.py --cv-only.
# The CV uses title + summary and links to the full description on projects.html.
# id: is the permanent link anchor; keep it unchanged when renaming a project.
# group: sets the portfolio section. cv: false keeps an entry out of the CV.
# Leave url: empty for client work without a public demo or repository.

## OpenModelKit
id: openmodelkit
summary: Open-weight LLM selection and evaluation
group: Applications & tools
kind: Independent tool · Model selection
stack: Open-weight LLMs · Model evaluation
link: Explore OpenModelKit
url: https://openmodelkit.netlify.app/

Developed a systematic screening workflow to narrow 500 Hugging Face model repositories to 39 candidates using task, language, licensing and adoption criteria. Defined evaluation criteria for tool calling, structured output, inference latency and deployment feasibility.

## Pathology report quality assurance
id: pathology-report-quality
summary: Agentic pathology report quality assessment
group: Research & ML systems
kind: Research · ECDP 2026
stack: Agentic workflows · Mistral 7B · Ollama · Hugging Face Spaces
link: Try the tool
url: https://huggingface.co/spaces/patolojiai/pathology-report-checker-skill

Designed and implemented an agentic workflow using a pathology report quality-control skill, with an interactive Hugging Face interface. Conducted local-inference experiments with Mistral 7B through Ollama to assess feasibility for privacy-sensitive healthcare settings. Presented the findings at ECDP 2026. [Research details](https://reportskill.patoloji.dev/)

## Small language model fine-tuning & optimization
id: slm-finetuning
summary: Fine-tuning, quantization and distributed training
group: Research & ML systems
kind: Independent research · LLM systems
stack: Unsloth · PyTorch Lightning · DeepSpeed ZeRO-2 · Quantization
link: GitHub
url: https://github.com/pelinbalci/SLM-FineTune

Conducted supervised fine-tuning experiments with open-weight models from 0.5B to 7B parameters, including Qwen2.5, Phi-4-mini and DeepSeek-R1-Distill. Explored distributed training on dual NVIDIA L4 GPUs and documented fine-tuning and quantization workflows through implementations and technical articles.

## Website chatbot
id: website-chatbot
summary: RAG assistant for technical notes
group: Applications & tools
kind: Personal project · RAG
stack: Sentence Transformers · Groq API · Gradio · Hugging Face Spaces · GitHub Actions
link: Try the chatbot
url: https://huggingface.co/spaces/pelinbalci/pelin-notes-chat

Built a RAG chatbot that answers questions about my technical notes and professional work. Sentence-transformer embeddings retrieve relevant content, and the Groq API generates responses through a Gradio interface. Deployed on Hugging Face Spaces with GitHub Actions CI/CD.

## Expli
id: expli
summary: Multimodal explanations for different learning modes
group: Applications & tools
kind: Personal project · AI learning assistant
stack: React · TypeScript · Gemini · KaTeX · Web Audio API · MediaRecorder API · Netlify
link: Try Expli
url: https://expli.netlify.app/

Designed an AI-powered explanation assistant that transforms complex text, images and audio into insights tailored to different learning modes, from simple analogies to technical explanations with mathematical notation.

## Information extraction from pathology reports
id: pathology-information-extraction
summary: BERT and GPT for clinical NLP
group: Research & ML systems
kind: Research · ECDP 2024
stack: Transformers · NER
link: Research poster
url: https://drive.google.com/file/d/1l9rPr03DtO9mIvyQzE9H3jETMRFoNfcw/view

Compared BERT-based named entity recognition models with GPT-based approaches for structured information extraction from semi-structured pathology reports. Presented the findings as a poster at ECDP 2024.

## Delivery and shift optimization for a fast-food chain
id: delivery-shift-optimization
summary: Delivery simulation and workforce scheduling
group: Applied ML & optimization
kind: Optimization · Client work
stack: Python · SimPy · Gurobi · SQL
link:
url:

Built a SimPy simulation of the delivery process (order assignment and delivery times) to model the current state. Calculated hourly driver targets from order distributions, then assigned full- and part-time shifts with a Gurobi model that minimizes the gap between target and assigned drivers. The new shifts were validated in the simulation before the live test. [result: e.g. delivery time or late deliveries before → after]

## Day-ahead energy imbalance direction prediction
id: energy-imbalance-prediction
summary: Day-ahead electricity system direction forecasting
group: Applied ML & optimization
kind: ML in production · Client work
stack: PyTorch · Databricks · SQL · Power BI
link:
url:

Predicts the hourly system imbalance direction for the next day for an energy company, using public EPİAŞ Transparency Platform data. Neural network in PyTorch, deployed on Databricks with weekly retraining and an automated prediction email to the customer. [result: e.g. accuracy vs. baseline, how long it ran]

## Occupancy detection on a microcontroller
id: occupancy-detection
summary: On-device occupancy classification
group: Embedded ML
kind: TinyML
stack: TensorFlow Lite · Neuton AI
link: GitHub
url: https://github.com/pelinbalci/Tinyml_Occupancy_Detection

On-device occupancy classifier, compared across TensorFlow Lite and Neuton AI.

## Audio and motion classifiers
id: audio-motion-classifiers
summary: Embedded audio and motion classification
group: Embedded ML
kind: TinyML
stack: Edge Impulse
link: Write-ups
url: https://pelinbalci.com/tinyml/2022/01/17/Audio-Classifier.html

Two embedded classifiers built end-to-end with Edge Impulse, with write-ups covering audio and motion classification. [Motion classifier write-up](https://pelinbalci.com/tinyml/2022/01/01/Motion-Classifier.html)

## Movie recommendation
id: movie-recommendation
summary: Personalized recommendations using collaborative filtering
group: Applications & tools
kind: Live app
stack: Python · TensorFlow · Streamlit
link: Open app
url: https://pelinbalci-movierecommendation.streamlit.app/

Developed a personalized movie recommendation engine using collaborative filtering with matrix factorization, deployed as an interactive Streamlit application. Users rate movies they have seen and receive suggestions based on their learned preferences.

## EasyOCR and language detection
id: easyocr-language-detection
summary: Image text extraction and language identification
group: Applications & tools
kind: Live app
stack: Python · EasyOCR · Streamlit · Hugging Face Spaces
link: Spaces
url: https://huggingface.co/pelinbalci

Two interactive Hugging Face Spaces: an EasyOCR application for extracting text from images, and a language-identification interface. Both use Streamlit. [Try EasyOCR](https://huggingface.co/spaces/pelinbalci/easyocr) · [Try language detection](https://huggingface.co/spaces/pelinbalci/LanguageDetection)

## Personal website — Tiny AI World
id: personal-website
summary: Interactive knowledge graph and technical portfolio
group: Applications & tools
kind: Personal project · Knowledge graph
stack: D3.js · Python · GitHub Pages
link: Explore the website
url: https://www.pelinbalci.com/

Designed and deployed a portfolio and technical-learning website that connects notes through an interactive knowledge graph. Markdown content is transformed into searchable site data and visualized with D3.js. [Source code](https://github.com/pelinbalci/pelinbalci.github.io)

## Quantization
id: quantization-notebook
summary: PyTorch and TensorFlow quantization experiments
group: Notebooks & tutorials
cv: false
kind: Notebook · Model optimization
stack: PyTorch · TensorFlow
link: View notebook
url: https://github.com/pelinbalci/LLM_Notebooks/blob/main/Quantization.ipynb

Interactive experiments with model quantization in PyTorch and TensorFlow. Explore the implementations and run the notebook to follow the workflow.

## Deep Dream from Scratch
id: deep-dream-notebook
summary: Neural network feature visualization
group: Notebooks & tutorials
cv: false
kind: Notebook · Feature visualization
stack: Python · PyTorch
link: View notebook
url: https://github.com/pelinbalci/deep-dream/blob/main/deep_dream_tutorial.ipynb

Explore how neural networks respond to visual features through a Deep Dream implementation in PyTorch. The notebook walks through feature visualization and the image optimization process.

## GPU requirements for fine-tuning
id: gpu-requirements-notebook
summary: GPU memory for fine-tuning methods
group: Notebooks & tutorials
cv: false
kind: Notebook · LLM systems
stack: Full fine-tuning · LoRA · QLoRA
link: View notebook
url: https://github.com/pelinbalci/SLM-FineTune/blob/main/Part_10_GPU_Requirement.ipynb

Calculate GPU memory components for full fine-tuning, LoRA and QLoRA, and compare the requirements across models and training approaches.
