After saving website vectors to a local database, they can be retrieved by performing a similarity search based around a query vector. The Deroute Local Search engine compares vectors using range nearest neighbor search with cosine similarity. The threshold distance used by the local search engine for nearest neighbor search is 0.5. The results for a given query are returned sorted and in the `search_ret` struct. The struct contains the labels (URLS), their corresponding distances and `k` the amount of values returned.
``` cpp
struct search_ret { 
    int k;
    float* distances;
    char** urls;

    ~search_ret();
};
```
