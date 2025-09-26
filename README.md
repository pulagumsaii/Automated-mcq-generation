🧠 Automated MCQ Generation Using NLP
An Automated Multiple Choice Questions Generation System using Natural Language Processing


📘 Abstract
Examinations and assessments are undergoing a tremendous revolution. Educational institutions are increasingly shifting towards online examinations, with a growing preference for objective (MCQ-based) assessments.
However, constructing MCQs manually is a time-consuming and effort-intensive task.
This project proposes a cost-effective and time-efficient automated MCQ generation system using Natural Language Processing (NLP) techniques.


The system:
Summarizes the input text using the BERT algorithm (Bidirectional Encoder Representations from Transformers).
Performs sentence mapping to generate relevant questions.
Generates distractors (incorrect options) using WordNet, a lexical database for English.
By leveraging BERT’s deep learning capabilities and WordNet’s semantic relationships, the system achieves faster and more accurate MCQ generation with minimal human intervention.


🧩 Introduction
With the rise of online learning and testing, educational institutions have adopted MCQ-based examinations to evaluate students efficiently.
However, teachers and examiners face difficulties in manually creating a large set of questions, especially for varied topics and difficulty levels.
This project introduces an Automated MCQ Generator that:
Takes any domain text as input,
Summarizes it using BERT,
Extracts keywords using the Python Keyword Extractor (PKE), and
Generates MCQs with appropriate distractors using WordNet.
The system aims to significantly reduce time, cost, and manual effort in question paper preparation while maintaining question quality and relevance.


⚙️ Proposed System
The proposed automated MCQ generation system follows a multi-stage NLP pipeline:
1️⃣ Text Summarization
Input text is summarized using BERT, which identifies the most important sentences and key ideas.
2️⃣ Keyword Extraction
Python Keyword Extractor (PKE) is used to extract significant keywords from the summarized text.
These keywords serve as the answers or key terms for MCQs.
3️⃣ Question Formation
Sentences containing keywords are restructured into questions by replacing the keyword with a blank.
4️⃣ Distractor Generation
Using WordNet, semantically similar words are identified to serve as distractors (incorrect options).
Only contextually relevant distractors are chosen to ensure question quality.
5️⃣ Final MCQ Construction
Each MCQ consists of a question, one correct answer (keyword), and three distractors.


🧮 Existing System

In existing assessment systems, teachers manually create questions by reading through large amounts of text.
This process is time-consuming, labor-intensive, and prone to repetition.


Manual MCQ generation:
Requires domain expertise
Is not scalable for large datasets
Lacks semantic diversity in options
The
proposed NLP-based system eliminates these issues by automating the entire pipeline using advanced machine learning and language models.

🧠 Technologies Used
Component	Description
  Programming Language	Python
  Frameworks / Libraries	NLTK, WordNet, PKE, Transformers
  Model Used	BERT (Bidirectional Encoder Representations from Transformers)
  Tools	Jupyter Notebook / VS Code
  Dataset	Custom text input (any domain)


🚀 How to Run the Project

Clone the repository:

git clone https://github.com/yourusername/automated-mcq-generation.git
cd automated-mcq-generation


Install dependencies:
pip install -r requirements.txt


Run the main script:
python main.py


Provide input text:

Paste your paragraph or upload a .txt file containing text.
The system will output a set of generated MCQs with options.



🧾 Example Output

Input Text:

“Natural Language Processing enables computers to understand and interpret human language.”

Generated MCQ:

Q: ______ enables computers to understand and interpret human language.

A) Deep Learning

B) Machine Vision

C) Natural Language Processing ✅

D) Computer Graphics



🌟 Advantages
Automated question generation saves time and effort
Uses deep learning-based summarization for accuracy
Contextually relevant distractors via WordNet
Works across multiple domains and subjects
Scalable and customizable
