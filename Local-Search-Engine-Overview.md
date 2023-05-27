## Local Search Engine
The local search engine manages the searching and storage of websites on a single user's machine. The three main functions it provides are:
* Embedding a Website
* Embedding a Query
* Nearest Neighbor Searching 

The search engine runs on the local host on port 5000 and listens for requests via http. **For more detailed documentation of the search engine and how it works see the other pages in the Local search engine section of the wiki**.

### Embedding a Website:
Takes the content of a website and produces a dense vector representation of the website. This vector and its corresponding label are saved locally on a given users machine.
![alt text](https://i.imgur.com/2Ya6U6I.png)

### Embedding a Query:
Given a search query will create a dense vector representation of the query.
![alt text](https://i.imgur.com/Ph37KYw.png)

### Nearest Neighbor Searching:
Given a vector returned from embedding a query will return a list of nearest neighbors related to the query.
![alt text](https://i.imgur.com/mtIO7DI.png)
