To interact with the local search engine and use its 3 main functions you send requests via HTTP. The local search engine runs on the local port 5000 and expects requests for each of the functions in the following formats documented below.
### Embedding a Website:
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