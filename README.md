<div align="center">

# Hi, I am Phạm Dương Hoàng

**Computer Science Student @ HUS-VNU | NLP & Machine Learning | Data Engineering**

</div>

---

## About Me

Hello! I am a Computer and Information Sciences student at Hanoi University of Science - Vietnam National University (HUS-VNU).

I am interested in natural language processing, machine learning, data engineering, and software development. I have worked on Vietnamese NLP research, data pipelines for an LLM-based translation system, and a team-built 2D game, while building a strong foundation in programming, object-oriented programming, data structures and algorithms, databases, operating systems, and web technologies.

---

## Current Focus

- Researching **Vietnamese NLP**: temporal reasoning and event ordering with **PhoBERT** and LLMs
- Building **data pipelines** for NLP datasets (crawling, cleaning, alignment, knowledge graphs)
- Learning and practicing **Java, .NET, SQL, HTML, CSS, JavaScript**
- Building web applications using **MVC architecture**
- Improving knowledge of **Object-Oriented Programming and Data Structures**
- Studying **Database Systems and Operating Systems**
- Practicing debugging and problem-solving skills

---

## What I Bring

- Strong academic foundation in Computer and Information Sciences
- Knowledge of programming fundamentals, algorithms, and databases
- Ability to learn new frameworks and technologies quickly
- Careful mindset in debugging and software testing
- Willingness to participate in training and real software development projects
- Interest in working in a professional software development environment

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">

### [Temporal Event Ordering for Vietnamese](https://github.com/23001880-max/vietnamese-temporal-event-ordering)

Student research project (team of 3, supervised by Dr. Hà Mỹ Linh): restoring the chronological order of events in Vietnamese biographies when the time expressions are partially or fully masked.

**Main Work:**

- Built an automated pipeline that crawls and filters Vietnamese Wikipedia biographies (Wikidata checks, sentence filtering)
- Created the TEO-TM dataset: 57,798 events of 5,841 people
- Fine-tuned **PhoBERT** as a pairwise ranker and recovered full timelines with **Borda Count**
- Evaluated three settings (time kept, one year masked, all years masked) with Kendall Tau, Spearman, Exact Match
- Reached **Kendall Tau 0.88 / Spearman 0.95**, outperforming zero-shot **DeepSeek-R1-Distill-Qwen-7B** and **Qwen2.5-14B** in all tested settings

**Tech Stack:**  
`Python` | `PyTorch` | `Transformers` | `PhoBERT` | `underthesea` | `Pandas` | `Kaggle GPU`

</td>
<td width="50%" valign="top">

### [Build Your AI Translator — SCI-Translate](https://github.com/duyanhtr130905/sci-translate)

A specialized English–Vietnamese scientific document translation system.  
The project applies Machine Translation, RAG, Translation Memory, and Knowledge Graph to improve terminology consistency and translation quality for scientific documents.

**My Role:**  
Data Engineer — responsible for building the data pipeline and preparing bilingual corpus/knowledge data.

**Main Tasks:**

- Collected English–Vietnamese scientific sentence data
- Cleaned and normalized raw text data
- Aligned bilingual EN–VI sentence pairs
- Removed duplicated data using hash-based deduplication
- Split corpus into train/test datasets
- Loaded translation memory data into PostgreSQL
- Seeded domain terminology into Neo4j Knowledge Graph
- Validated dataset schema, language quality, and corpus statistics

**Tech Stack:**  
`Python` | `Scrapy` | `Pandas` | `SQLAlchemy` | `PostgreSQL` | `Neo4j` | `FastAPI` | `RAG` | `Docker`

</td>
  </tr>

  <tr>
    <td width="50%" valign="top">

### [YouTube Channel Revenue Prediction](https://github.com/23001880-max/machine-learning-project)

A machine learning project that predicts YouTube channel revenue using channel performance metrics such as views, likes, comments, subscribers, watch time, and published videos.

**My Role:**  
Machine Learning Developer

**Main Tasks:**

- Built a Linear Regression model for YouTube revenue prediction
- Implemented LDA for supervised dimensionality reduction
- Applied K-Means clustering for unsupervised data analysis
- Trained and evaluated machine learning models on processed YouTube revenue data
- Used regression metrics such as MAE, RMSE, and R² to measure model performance
- Worked with YouTube revenue datasets from 2018–2020
- Analyzed model results and compared performance across experimental settings

**Tech Stack:**  
`Python` | `Pandas` | `NumPy` | `scikit-learn` | `Matplotlib` | `Seaborn` | `Linear Regression` | `LDA` | `K-Means`

</td>
<td width="50%" valign="top">

### Library Management System

A web-based library management system built with a separated frontend and backend architecture.  
The system supports book management, user management, borrowing records, ledger tracking, and library operation management.

**My Role:**  
Implemented the **User Borrow History** feature.

**Main Tasks:**

- Built user borrow history page
- Integrated frontend with backend API
- Displayed borrowing history by user
- Retrieved related user, book, and transaction data
- Worked with existing team project structure

**Tech Stack:**  
`Vue.js 3` | `Vite` | `Axios` | `PHP` | `MySQL` | `REST API`

</td>
  </tr>

  <tr>
    <td width="50%" valign="top">

### [Keep Fighting And Earning — 2D Roguelike Game](https://github.com/Gumaisme2005/Keep-Fighting-And-Earning)

A team-built 2D roguelike dungeon crawler with procedurally generated floors, multiple heroes, bosses, shops, and a combat replay system.

**My Contributions:**

- Designed two bosses: **Chimera Scorpion** (shifts between four forms, each with its own attacks) and **Orc Warlord** (war cry that summons soldiers)
- Made floor bosses chosen by the run seed, reproducible for the same seed
- Built cutscenes with a reusable dialogue bubble system and seed settings in the main menu
- Added hero voice and sound effects
- Wrote automated headless test suites that run in GitHub Actions CI

**Tech Stack:**  
`Godot 4` | `GDScript` | `GitHub Actions` | `Git`

</td>
<td width="50%" valign="top">

### Task Management System — In Progress

A simple web-based system for managing tasks, deadlines, and work progress.  
This project is designed to practice CRUD operations, MVC architecture, database design, and basic user interface development.

**Planned Features:**

- Create, update, delete, and view tasks
- Manage task status: To Do, In Progress, Done
- Search and filter tasks by status or keyword
- Store task data in a relational database
- Display task progress statistics

**Tech Stack:**  
`ASP.NET MVC` | `C#` | `SQL Server` | `HTML` | `CSS` | `JavaScript` | `Bootstrap`

</td>
  </tr>

</table>

---

## Tech Stack

<h3 align="center">Programming & Web Development</h3>

<p align="center">
  <img src="https://img.shields.io/badge/JAVA-E67E22?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/JAVASCRIPT-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white" />
  <img src="https://img.shields.io/badge/VUE.JS-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/VITE-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/BOOTSTRAP-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />
</p>

---

<h3 align="center">Backend, Database & Data Pipeline</h3>

<p align="center">
  <img src="https://img.shields.io/badge/FASTAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/REST%20API-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL%20SERVER-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/MYSQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/POSTGRESQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/NEO4J-4581C3?style=for-the-badge&logo=neo4j&logoColor=white" />
  <img src="https://img.shields.io/badge/PANDAS-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/SCRAPY-60A839?style=for-the-badge&logo=scrapy&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLALCHEMY-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" />
</p>

---

<h3 align="center">Data Science & Machine Learning</h3>

<p align="center">
  <img src="https://img.shields.io/badge/MACHINE%20LEARNING-102230?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/SCIKIT--LEARN-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/NUMPY-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/MATPLOTLIB-11557C?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SEABORN-4C78A8?style=for-the-badge&logo=python&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LINEAR%20REGRESSION-34495E?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/K--MEANS-8E44AD?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/LDA-2C3E50?style=for-the-badge&logo=python&logoColor=white" />
</p>

---

<h3 align="center">NLP & Deep Learning</h3>

<p align="center">
  <img src="https://img.shields.io/badge/PYTORCH-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/HUGGING%20FACE-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/PHOBERT-1E3A8A?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/LLM-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/KAGGLE-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" />
</p>

---

<h3 align="center">RAG & System Architecture</h3>

<p align="center">
  <img src="https://img.shields.io/badge/RAG-2C3E50?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/KNOWLEDGE%20GRAPH-4581C3?style=for-the-badge&logo=neo4j&logoColor=white" />
  <img src="https://img.shields.io/badge/TRANSLATION%20MEMORY-34495E?style=for-the-badge&logo=googletranslate&logoColor=white" />
  <img src="https://img.shields.io/badge/CHROMADB-5B5FC7?style=for-the-badge&logo=databricks&logoColor=white" />
</p>

---

<h3 align="center">Frameworks & Software Engineering</h3>

<p align="center">
  <img src="https://img.shields.io/badge/ASP.NET%20MVC-68217A?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/RAZOR-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/LINQ-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/SPRING%20BOOT-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/GODOT%204-478CBF?style=for-the-badge&logo=godotengine&logoColor=white" />
  <img src="https://img.shields.io/badge/GDSCRIPT-355570?style=for-the-badge&logo=godotengine&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OOP-34495E?style=for-the-badge&logo=codeforces&logoColor=white" />
  <img src="https://img.shields.io/badge/MVC%20ARCHITECTURE-2C3E50?style=for-the-badge&logo=framework&logoColor=white" />
  <img src="https://img.shields.io/badge/DATA%20STRUCTURES-1F618D?style=for-the-badge&logo=leetcode&logoColor=white" />
  <img src="https://img.shields.io/badge/ALGORITHMS-8E44AD?style=for-the-badge&logo=thealgorithms&logoColor=white" />
</p>

---

<h3 align="center">Tools & Deployment</h3>

<p align="center">
  <img src="https://img.shields.io/badge/GIT-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/GITHUB%20ACTIONS-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/DOCKER-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/VS%20CODE-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" />
  <img src="https://img.shields.io/badge/LINUX-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
</p>

---

## Connect With Me

**Email:** hoangpham14111977@gmail.com  
**LinkedIn:** https://www.linkedin.com/in/pdh153  

---

Open to internship opportunities in Data / AI / NLP and software development, training programs, and technical collaborations.
