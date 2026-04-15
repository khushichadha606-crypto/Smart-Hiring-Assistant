#  AI Recruitment Screening System

An intelligent recruitment screening system that ranks candidates based on their suitability for a job role using Natural Language Processing (NLP) and weighted scoring.

---

##  Project Overview

This project simulates a real-world hiring process where multiple candidates are evaluated against a job description.

It uses:

* **TF-IDF Vectorization** to analyze text similarity
* **Cosine Similarity** to match candidate skills with job requirements
* **Weighted Scoring Model** to rank candidates

The final output provides:

* Ranked candidates
* Suitability scores
* Hiring recommendations

---

##  Features

 Automated candidate ranking
 Skill matching using NLP
 Multi-factor evaluation (skills, experience, education, certifications)
 Final hiring recommendation labels
 Export results as CSV

---

##  How It Works

### Step 1: Dataset Creation

A synthetic dataset of candidates is created with:

* Name
* Skills
* Experience
* Education
* Certifications

---

### Step 2: Job Description Input

A job description is defined to represent hiring requirements.

---

### Step 3: Text Processing

* TF-IDF converts text into numerical vectors
* Skills and job description are transformed

---

### Step 4: Similarity Calculation

* Cosine similarity is used to compare candidates with the job description
* Each candidate gets a **similarity score**

---

### Step 5: Score Normalization

* Experience and certifications are normalized
* Education is converted into numerical values

---

### Step 6: Final Scoring Model

The final score is calculated using:

* 50% → Skill Match (Similarity Score)
* 20% → Experience
* 15% → Education
* 15% → Certifications

---

### Step 7: Candidate Ranking

Candidates are sorted based on their final score.

---

### Step 8: Decision Labels

Candidates are classified as:

*  Strong Fit
*  Moderate Fit
*  Low Fit

---

### Step 9: Output Generation

The system generates a final structured dataset and exports it as:

```
recruitment_screening_output.csv
```

---

##  Technologies Used

* Python 
* Pandas
* NumPy
* Scikit-learn
* TF-IDF Vectorizer
* Cosine Similarity

---

##  Project Structure

```
AI-Recruitment-Screening-System/
│
├── recruitment_model.ipynb
├── recruitment_screening_output.csv
└── README.md
```

---

##  Use Cases

* HR candidate screening
* Resume filtering systems
* Talent acquisition analytics
* AI-based hiring tools

---

##  Note

This is a **learning/demo project** and not a production-level hiring system.
The scoring logic is simplified and may not reflect real-world hiring complexities.

---

##  Author

Developed as part of an academic project to demonstrate the application of AI in HR and recruitment.

---

##  Future Improvements

* Integration with real resumes
* Advanced NLP models (BERT, embeddings)
* Bias detection and fairness checks
* Web-based dashboard

---

 *"Making hiring smarter with AI."*
