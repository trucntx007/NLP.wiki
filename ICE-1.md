# Import library
`from bs4 import BeautifulSoup
import urllib.request
import nltk
from nltk.corpus import stopwords
`


# Tutorial
`response = urllib.request.urlopen('http://php.net/')
html = response.read()
print(html)
`

`soup = BeautifulSoup(html,"html5lib")
text = soup.get_text(strip=True)
print(text)
`

`
tokens = [t for t in text.split()]
print(tokens)
`
`
freq = nltk.FreqDist(tokens)
freq.plot(10, cumulative=False)
`

`
clean_tokens = tokens[:]
sr = stopwords.words('english')
`

`
for token in tokens:
    if token in stopwords.words('english'):
        clean_tokens.remove(token)
`

`
freq = nltk.FreqDist(clean_tokens)
freq.plot(10, cumulative=False)
`

`
values = list(freq.items())
values = sorted(values, key=lambda x: x[1], reverse=True)[:10]
print(values)

`

# Coding Exercise

### grab page content
`response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')
html = response.read()
print(html)
`
### clean the text
`soup = BeautifulSoup(html,"html5lib")
text = soup.get_text(strip=True)
print(text)
`

### get tokens
`
tokens = [t for t in text.split()]
print(tokens)
`

### Count word frequency & create distribution of top 10
`
freq = nltk.FreqDist(tokens)
freq.plot(10, cumulative=False)
`

### Removing stop words
`
clean_tokens = tokens[:]
sr = stopwords.words('english')
for token in tokens:
    if token in stopwords.words('english'):
        clean_tokens.remove(token)
`

### Plot the distribution without stop words
`
freq = nltk.FreqDist(clean_tokens)
freq.plot(10, cumulative=False)
`

### get list of top 10 tokens
`
values = list(freq.items())
values = sorted(values, key=lambda x: x[1], reverse=True)[:10]
print(values)
`


# Another plot
`import matplotlib.pyplot as plt`

### create values for bar chart
`x = range(1, len(values) + 1)
labels = [tup[0] for tup in values]
y = [tup[1] for tup in values]
`

### plot and rotate ticks
`plt.bar(x, y, tick_label=labels)
plt.xticks(rotation=45)
`