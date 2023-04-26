## Local Search Engine
The local search engine manages the searching and storage of websites on a single user's machine. The local search engine has three main functionalities: store a website, generate a representation for a query, and search a local database. The backend search engine runs on the local host on port 5000 and listens for requests via http.
### Embedding a Website:
Given a valid URL will generate and store a dense vector representation of the websited content.
![alt text](https://i.imgur.com/2Ya6U6I.png)
#### POST request URL
``` shell
http://127.0.0.1:5000/embedUrl
```
#### Example Config
```javascript
var options={
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify({ url: url}),
}
```
#### Response
```
{'response': 'Error'}
or
{'response': 'Done'}
```

### Embedding a Query:
Given a valid single line of text will generate and return a dense vector representation.
![alt text](https://i.imgur.com/Ph37KYw.png)
#### POST request URL
``` shell
http://127.0.0.1:5000/embedQuery
```
#### Example Config
```javascript
var options={
  method: 'POST',
  headers: {
  'Content-Type': 'application/json',
  },
  body: JSON.stringify({ query: search_query}),
};
```
#### Response
```
{vector: dense_vector}
```
### Searching:
Given a vector returned by `embedQuery` will return a list of nearest neighbors related to the query.
![alt text](https://i.imgur.com/mtIO7DI.png)
#### POST request URL
``` shell
http://127.0.0.1:5000/search
```
#### Example Config
```javascript
var options={
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify({ vector: dense_vector}),
}
```
#### Response
```
[{"dist":float,"url":url},
...
{"dist":float,"url":url}]
```
### Test Scripts:
#### build_dataset.py
Builds a dataset of websites taken from urls.txt
#### query.py
Querys dataset built by previous script