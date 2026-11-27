# 🧠 Named Entity Recognition (NER) using spaCy

This project demonstrates **Named Entity Recognition (NER)** using the spaCy NLP library. It uses a pretrained English language model to identify and extract important entities such as person names, organizations, locations, dates, and monetary values from text.

## 📊 What This Project Does

- Identifies named entities from text.
- Extracts person names, organizations, and locations.
- Recognizes dates, monetary values, and other entities.
- Displays entity names along with their entity labels.
- Provides explanations for entity labels using spaCy.

## 🔄 NLP Workflow

Install spaCy Library  
⬇️  
Load Pretrained English Model  
⬇️  
Provide Input Text  
⬇️  
Process Text using spaCy  
⬇️  
Extract Named Entities  
⬇️  
Display Entity Names and Labels  
⬇️  
Understand Entity Categories

## 📊 Dataset Information

This project uses manually provided text examples instead of an external dataset.

**Sample Text Examples:**

- Virat Kohli and Delhi
- Mary, HR department, The Ritz London
- Apple, U.K., $1 billion, Tim Cook, London

**Entity Categories:**
- `PERSON` – Names of people.
- `ORG` – Organizations and companies.
- `GPE` – Countries, cities, and states.
- `LOC` – Non-GPE geographical locations.
- `MONEY` – Monetary values.
- `DATE` – Dates and time periods.

## 🧠 Key Concepts Covered

### 1. Natural Language Processing (NLP)
- NLP helps computers understand and process human language.
- It is used for text analysis, language understanding, and information extraction.
- Named Entity Recognition is an important NLP task.

### 2. Named Entity Recognition (NER)
- NER identifies important names and entities from unstructured text.
- It classifies entities into predefined categories such as PERSON, ORG, GPE, and MONEY.
- It helps extract meaningful information from sentences.

### 3. spaCy Library
- spaCy is a Python library used for advanced Natural Language Processing.
- It provides pretrained models for processing and analyzing text.
- It supports tokenization, entity recognition, and linguistic analysis.

### 4. Pretrained English Model
- Uses `en_core_web_sm`, a small pretrained English language model.
- Recognizes named entities from English text.
- No custom model training is required for these examples.

### 5. Entity Labels and Explanations
- `entity.text` extracts the recognized entity.
- `entity.label_` returns the entity category.
- `spacy.explain()` provides a description of the entity label.

### 6. Document Processing
- The `nlp()` function processes input text.
- The processed document is stored in a spaCy `Doc` object.
- `doc.ents` returns the recognized entities.

## 🛠️ Tech Stack

- **Python** – Programming language
- **spaCy** – Natural Language Processing library
- **en_core_web_sm** – Pretrained English language model

## 📈 Machine Learning Operations Performed

| Operation | Function / Class | Purpose |
|---|---|---|
| Library Import | `import spacy` | Imports the spaCy library |
| Model Loading | `spacy.load("en_core_web_sm")` | Loads pretrained English NLP model |
| Text Input | `text = "..."` | Provides input text |
| Text Processing | `nlp(text)` | Processes text using spaCy |
| Entity Extraction | `doc.ents` | Extracts named entities |
| Entity Iteration | `for ent in doc.ents` | Iterates through recognized entities |
| Entity Text | `ent.text` | Retrieves entity name |
| Entity Label | `ent.label_` | Retrieves entity category |
| Label Explanation | `spacy.explain(ent.label_)` | Explains the entity category |

## 💡 Key Learnings

1. Understanding Natural Language Processing and Named Entity Recognition.
2. Using spaCy for text processing and entity extraction.
3. Loading and working with pretrained NLP models.
4. Identifying people, organizations, locations, and monetary values.
5. Understanding entity labels and their meanings.
6. Extracting useful information from unstructured text.

## 📁 Project Structure

```text
Named-Entity-Recognition/
│
├── NER.ipynb
│
└── README.md
```

## 🚀 Future Improvements

- Perform NER on large text datasets.
- Extract entities from PDF documents and web articles.
- Explore custom Named Entity Recognition models.
- Build an automated information extraction system.
- Visualize recognized entities using spaCy's `displacy`.