# Final Project
Class: Applied Machine Learning  
Author: Alex Searle

## Summary
This goal of this project was to predict whether or not an article is fake news.
### Video
Here is the link to the [video](https://mediaspace.bucknell.edu/media/Applied%20Machine%20Learning%20Final%20Project%20Video/1_wtczle49) explaining
my final project.
### Packages
Conda was used as the base environment used for this project.
```aiignore
- PyTorch
- NLTK
- Gensim
- Transformers (hugging face)
- VaderSentiment
- SkLearn
```
### The Data
The data that was used for this task was a dataset of political news articles from 2016 and 2017, in 
the data set was the title of the article, the text of the article, the subject of the article, its publication
date, and our target variable of it being real or fake news. The dataset can be found 
[here](https://huggingface.co/datasets/ErfanMoosaviMonazzah/fake-news-detection-dataset-English).

### Data Prep
For the data prep we fixed an inconsistency with the subject variable as there was politics and politicsNews which are the
same categories. We then also created word count vectors for the title and text for modeling and EDA. We also found the entropy
of the different words to be used for EDA.
### EDA
In our EDA we found that our variable was very balanced with a split of 51.59% Fake news and 48.41% Real news. During
the EDA we also looked at the word counts of the words in the dataset and we found that some of the most commonly occuring 
words were 'trump', 'clinton', and 'obama' which makes sense as all the news was political news. What was interesting about
this however is in the graphs of the distributions of Fake and Real news by their names appeared to be skewed towards 
Fake news but the entropy of these words was high showing that they were potentially not great candidates for being able to 
discriminate. We then looked at the words with low entropy and high counts, and found interesting results as these words
did not seem like they would only appear in one type of news for example one of the words was 'backpedal' which only occurred in 
Fake news.
### Modeling
For our modeling we tried out five different models:
- Gaussian Naive Bayes
- BERT Fine-tune
- LSTM with word2Vec embedding
- LSTM with learned embedding
- Transformer Encoder  
  
The models that performed best on this task were the Gaussian Naive Bayes and the BERT-Fine-tune. 
The scores they achieved are shown below:

__Test Performance__:  

| Model          | Accuracy | F1    | AUC   |  
|----------------|----------|-------|-------|  
| Naive Bayes    | 86.7%    | 87.2% | 87.1% |  
| BERT Fine Tune | 99.9%    | 99.9% | 99.9% |  

## Conclusion
### Which Model is Best
The model with the best performance is obviously the BERT-Fine-tune however I do not think that this is the best model
because there is a high probability that BERT was originally trained on some or all of the data in this dataset and we could
only confirm this high performance with further testing of more recent articles. So this is why I recommend the Naive Bayes
as the model to use as it does not have this issue and we know that it has good generalization performance.
### Challenges
There were some challenges with this project. First I had to learn basic NLP techniques as this is something that I had never 
done before, I also had to learn more PyTorch as I had only used it a little in the past. Another unexpected challenge was getting 
the Naive Bayes model to train as the dataset was very large but, I figured out that I just need to downcast the variables and this 
shrunk the dataset enough to the point where it trained easily.


