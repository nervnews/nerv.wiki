# Exploring Sentiment Analysis with Node.js

Right now I've found 3 modules that could be used for our news aggregator app: `sentiment`, `emotional` and `polarity`.

### Sentiment

__Documentation__: https://www.npmjs.com/package/sentiment

This module accepts a string and returns an object containing the following:
* **Score**: A positive or negative integer according to the general analysis of the text.
* **Comparative**: A positive or negative float value (still unclear what it stands for).
* **Tokens**: Breaks the string down into an array of words (all words are included).
* **Words**: Isolates the particular words that are taken into account by the module for the analysis.
* **Positive**: Words taken form the `words` array that are considered positive by the module.
* **Negative**: Words taken from the `words` array that are considered negative by the module.

### Emotional

__Documentation__: https://www.npmjs.com/package/emotional

This module is especially useful because it can assess a level of subjectivity. It could indicate whether an article is the reflection of a personal opinion or is citing objective facts. It also provides individual adjective assessment.

In order to be used, it first needs to load its database.

```
const emotional = require('emotional')

emotional.load(() => {
    //Code goes in here
}
```

Once the database is loaded, there are 2 main functions that can be called: `emotional.get(string)`, which gives a complete analysis, and `emotional.positive(string)`, which returns True or False depending on the general analysis.

When calling emotional.get and passing it a string we receive an object containing:
* **Polarity**: A positive or negative float between **-1.0** and **1.0** representing the overall positive or negative assessment of the string.
* **Subjectivity**: A float value between **0.0** and **1.0** representing the degree of opinionated words or adjectives used (whether the sentence seems to express a fact or an opinion).
* **Assessments**: An array of arrays containing adjectives taken into account by the module with their own assessment level of polarity and subjectivity. Adjectives that relate to one another in the sentence (ex: `"Amazingly beautiful", "shamelessly proud"`, etc...) are assessed together.

### Polarity

__Documentation__: https://www.npmjs.com/package/polarity

This module takes an array of words as argument. It can work well in combination with the sentiment module which tokenizes the string it receives.
 
When called, polarity returns an object containing:
* **Polarity**: Positive or negative integer based on the overall analysis of the array of words passed as argument.
* **Positivity**: Integer value describing the degree of positive words detected.
* **Negativity**: Integer value describing the degree of negative words detected.
* **Positive**: Array containing the words assessed as positive.
* **Negative**: Array containing the words assessed as negative. 


## Code Snippet For Testing

```
const express = require('express')

const app = express()
app.set('port', process.env.PORT || 4444);

app.listen(app.get('port'), () => {
   console.log(`The magic happens on port`, app.get('port'));
});

const statement = 'I love working on this great project. Some things are amazingly difficult to understand but the learning experience is amazing.'

app.get('/sentiment', (req, res) => {                                                                              

 emotional.load(() => {                                                                                                     
        const emotions = emotional.get(article)                                                                            
        emotions['positive'] = emotional.positive(article)                                                                         
        const sentimentData = sentiment(article)                                                                                   
        const polarityData = polarity(sentimentData.tokens)                                                               
        const data = {                                                                                                      
             'Emotions' : emotions,                                                                                 
             'Sentiment' : sentimentData, 
             'Polarity' : polarityData
        }                                                                                                                                                                                       
      res.send(data)                                                                                                      
   })                                                                                                             
});

```