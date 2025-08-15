**IMDb Classifier Project**

Fallon Studio Project
1)	NLP and Dataset prep – I first cleaned up the dataset removing the symbols like :,”” etc then I tokenized it using nltk tokenizer then implemented stopwords and finally used lemmatization to reduce words like from simpler to simple to improve runtime.
2)	Rationale - These were the prompt variations used Direct Classification, Step-by-Step Reasoning, Few-Shot Examples. 
3)	Model – Fine tuned the DistilBERT model sentiment classifier
4)	Troubleshooting – Since the model is already trained on sentiments if you directly input it to sentiments(positive or negative) finetune it would unnecessarily train again so we just train from after the checkpoint.

