Welcome to the bootcamp wiki!
Robert:
# coding: utf-8

# In[2]:

import requests
from bs4 import BeautifulSoup
def process_url (url):
    response    = requests.get(url)
    soup        = BeautifulSoup(response.text, 'lxml')
    articles    = soup.find_all('div', 'r-ent')
    links       = soup.find_all('div', 'btn-group btn-group-paging')
    return articles, links
# In[15]:

def get_content_from_articles(articles):
    
    meta = articles.find('div', 'title').find('a')
    title = meta.getText().strip()
    if("我" in title):
        print (title)
# In[16]:
url = 'https://www.ptt.cc/bbs/movie/index.html'
articles, links = process_url (url)


# In[17]:

for article in articles:
    get_content_from_articles(article)

