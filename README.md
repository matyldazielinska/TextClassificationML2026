# TextClassificationML2026
This project compares four machine learning methods (Logistic Regression, Decision Tree, LSTM, and BERT) for binary text classification of offensive speech on Twitter. The goal is to compare the two approaches: classical and neural networks, as well as to compare each model and evaluate how effective they are at binary classification.
The project was completed as part of the Machine Learning course at the University of Antwerp. 
Dataset:
Annotated tweets labeled as offensive or non-offensive were loaded using the Hugging Face datasets library. The class distribution is imbalanced. The general preprocessing includes removal of 'noise', tokenization, vectorization and padding and/or truncation for NN models. 
Evaluation:
Due to class imbalance, the macro-averaged F1-score was selected as the primary comparison metric, but other standard metrics were also included. 
Key findings: 
Classical ML models proved a strong baseline for text classification, with Logistic Regression performing quite well in comparison to other models. BERT, with its pre-trained embeddings, exhibited the best score for natural language classification. LSTM showed the worst behaviour due to the class imbalance and the limited amount of data. 


