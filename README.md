1.	Install required libraries 
o	pandas 
o	numpy 
o	matplotlib 
o	scikit-learn 
o	google-play-scraper 
o	transformers 
o	datasets 
o	accelerate 
o	torch 
o	gensim 
o	nltk 
2.	Import all required Python libraries 
3.	Create project folders 
o	Data 
o	Models 
o	Figures 
o	Metrics 
o	Topics 
4.	Set project configuration 
o	eSewa package ID 
o	Khalti package ID 
o	Start date 
o	End date 
o	Language and country 
o	Random seed 
5.	Collect Google Play Store reviews 
o	Collect eSewa reviews 
o	Collect Khalti reviews 
o	Store review text 
o	Rating 
o	Review date 
o	App version 
6.	Save the raw dataset 
7.	Clean the review data 
o	Remove missing reviews 
o	Remove duplicate reviews 
o	Remove URLs 
o	Remove unnecessary spaces 
o	Normalize text 
8.	Create sentiment labels from ratings 
o	1–2 stars = Negative 
o	3 stars = Neutral 
o	4–5 stars = Positive 
9.	Save the cleaned and labelled dataset 
10.	Perform exploratory data analysis 
o	Total reviews 
o	Reviews by app 
o	Positive reviews 
o	Neutral reviews 
o	Negative reviews 
11.	Create graphs 
o	Overall sentiment distribution 
o	eSewa vs Khalti sentiment 
o	Monthly sentiment trend 
12.	Split the dataset 
o	70% Training 
o	15% Validation 
o	15% Testing 
13.	Create the baseline model 
o	Convert review text using TF-IDF 
o	Train Logistic Regression 
14.	Evaluate the baseline model 
o	Accuracy 
o	Precision 
o	Recall 
o	F1-score 
o	Classification report 
o	Confusion matrix 
15.	Load DistilBERT tokenizer 
16.	Tokenize training, validation and test reviews 
17.	Load DistilBERT model for three sentiment classes 
o	Negative 
o	Neutral 
o	Positive 
18.	Configure the Hugging Face Trainer 
19.	Fine-tune DistilBERT using the training dataset 
20.	Validate the model during training 
21.	Save the best DistilBERT model 
22.	Test DistilBERT on the test dataset 
23.	Evaluate DistilBERT 
o	Accuracy 
o	Precision 
o	Recall 
o	F1-score 
o	Classification report 
o	Confusion matrix 
24.	Compare the two models 
o	TF-IDF + Logistic Regression 
o	DistilBERT 
25.	Select the better-performing model 
26.	Use trained DistilBERT to predict sentiment for all reviews 
27.	Extract only predicted negative reviews 
28.	Perform additional preprocessing for LDA 
o	Tokenization 
o	Stop-word removal 
o	Lemmatization 
o	Remove unnecessary words 
29.	Create the dictionary and document-term corpus 
30.	Train several LDA models 
o	Example: 2 to 10 topics 
31.	Calculate topic coherence 
32.	Select the best number of topics 
33.	Extract important words from each LDA topic 
34.	Interpret the generated topics 
35.	Assign complaint categories, such as: 
o	Login/access problems 
o	Transaction failures 
o	Refund delays 
o	KYC problems 
o	Customer-support problems 
o	App-performance problems 
36.	Assign a dominant topic to each negative review 
37.	Find representative reviews for each topic 
38.	Calculate complaint-theme frequency 
39.	Compare complaint themes between eSewa and Khalti 
40.	Create graphs for complaint topics 
41.	Convert the model results into business insights 
42.	Identify which service problems should receive higher priority 
43.	Save all final results 
o	CSV files 
o	Model files 
o	Evaluation metrics 
o	Graphs 
o	LDA topics 
44.	Use the results in the thesis Findings and Results chapter 
45.	Discuss limitations and challenges 
o	Data collection 
o	Noisy reviews 
o	Mixed language 
o	Class imbalance 
o	DistilBERT computational requirements 
o	LDA topic interpretation 
46.	Write the conclusion 
o	Summarize sentiment results 
o	Summarize complaint topics 
o	Compare eSewa and Khalti 
o	Explain practical value 
47.	Write future work 
o	More digital wallets 
o	Larger dataset 
o	Nepali/multilingual models 
o	Other transformer models 
o	Real-time monitoring system 
Overall Project Flow
Google Play Reviews → Data Cleaning → Sentiment Labelling → Train/Test Split → TF-IDF Baseline → DistilBERT → Model Evaluation → Negative Reviews → LDA Topic Modelling → Complaint Themes → Business Insights → Thesis Findings

