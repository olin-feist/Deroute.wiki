Deroute uses two local databases, **searching database** and **embedding dictionary** (_model_). An important distinction between the searching and embedding databases is that search uses 32 bit floats while the embedding dictionary uses 16 bit floats for reduced memory. 
## Searching Database
### On Disk Database:
The searching database consists of two files vectors.bin and urls.bin (names can vary). The vectors.bin contains all of the vectors saved for searching and urls.bin contains the 1-1 mapping of vectors to a url (label).
#### vectors.bin format:
```bash
<number of vectors> <dimensions>
<float> <float> ... <float>
.
.
.
<float> <float> ... <float>
```
#### urls.bin format:
```bash
<url>
.
.
.
<url>
```

### In Memory Database:
During runtime the urls and vectors are loaded in memory with the `URLVectorIndex` data structure, once loaded the index can be updated when needed but only with the same files used to initially load.
```cpp
class URLVectorIndex{
    private:
        faiss::IndexFlatIP search_index;    
        std::vector<std::string> urls;     
        int d;                            
        int nb;                           
        int nq;                             
        char* vectors_path;                 
        char* urls_path;                    
        bool isLoaded;                     

    
    public:
        URLVectorIndex();
        ~URLVectorIndex();
        int load(char* vectors_p, char* urls_p);
        int update();
        search_ret* search(float* queries);
        
};
```
## Embedding Dictionary
In order to convert words to vectors the search engine uses a `Dictionary` to map the words to their corresponding representation. A variant of the Fowler–Noll–Vo hash function is used to index words. The on disk storage of the dictionary is discussed in the [compressing FastText](https://github.com/olin-feist/Deroute/wiki/Embedding-Model-Compression) section.
```cpp
class Dictionary{
    private:
        
        std::vector<int32_t> word2indx;                       
        std::vector<std::string> words;                         
        std::vector<real> dense_vectors;                    
        int dimensions;                                        
        int entrys;                                          
        int32_t bucket_size= BUCKETS;                           
        
        uint32_t hash(const std::string& str) const;            
        int32_t get_id(const std::string& word);                

    public:
        Dictionary();
        ~Dictionary();
        void load(const std::string& path);                     
        void get_vector(Vector& vec, const std::string& word); 
        int get_dimensions();                                 
};
```