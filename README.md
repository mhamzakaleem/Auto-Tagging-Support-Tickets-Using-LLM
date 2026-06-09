# Auto Tagging Support Tickets Using LLM

## Objective

The objective of this project is to automatically classify customer support tickets into relevant categories using Large Language Models (LLMs). The system predicts the top three most probable tags for each ticket, helping organizations automate ticket routing and improve support efficiency.

Customer support teams receive a large number of tickets covering various issues such as billing problems, account access issues, technical errors, performance concerns, and feature requests. Manually categorizing these tickets is time-consuming and prone to inconsistency.

This project leverages LLM-based text classification techniques to automatically assign categories to support tickets and rank the most relevant tags.


## Methodology / Approach

### 1. Data Loading and Exploration

* Loaded the support ticket dataset.
* Analyzed ticket categories and class distribution.
* Performed basic exploratory data analysis (EDA).

### 2. Zero-Shot Classification

* Used the Hugging Face `facebook/bart-large-mnli` model.
* Classified tickets without any task-specific training.
* Generated category predictions directly from natural language descriptions.

### 3. Few-Shot Learning

* Provided example ticket-tag pairs within prompts.
* Improved contextual understanding through prompt engineering.
* Compared performance with the zero-shot approach.

### 4. Top-3 Tag Prediction

* Ranked labels based on model confidence scores.
* Returned the three most probable categories for each ticket.

### 5. Performance Evaluation

* Measured classification accuracy.
* Generated classification reports.
* Compared zero-shot and few-shot approaches.

---

## Key Results / Observations

* The LLM successfully classified support tickets into multiple categories.
* Zero-shot classification provided strong baseline performance without requiring training data.
* Few-shot learning improved prediction quality by supplying example ticket-tag pairs.
* Top-3 tag ranking provided better flexibility for real-world ticket routing systems.
* The approach demonstrates how modern language models can automate support operations with minimal manual effort.
