The Deroute search engine creates embeddings through these steps:
1. Pre process text
2. Generate term frequencies
3. Get embedding
3. Output

### 1. Pre process data
To normalize the text all non-ascii, non-letter and stop words are removed from the text. Additionally all text is lowercased and trimmed of empty lines. Most of the parsing is achieved using the native C++ regex library.

### 2. Generate term frequencies
Before getting the embeddings each unique word in the text must receive a weight in the form of its term frequency. This is achieved through the `term_frequency` datastructure. Additionally weights deemed too large are clipped down in order to prevent large texts with a certain common words from being pulled too close to a single word.
```cpp
class term_frequency{
    private:
        std::unordered_map<std::string, int> term_map;      //Mapping of word to frequency
        int n_terms;                                        //Number of total term
        int outlier;

    public:
        term_frequency(const std::string& text);
        ~term_frequency();
       void TF_Vector(Vector& svec,const std::string& text); 
};
```
### 3. Get embeddings
Once the term frequency weight for each of the words in the text is known an average weighted embeddings of all the words in the text is calculated and then subsequently L2 normalized. Word embeddings are fetched via the learned dictionary discussed in the [local database](https://github.com/olin-feist/Deroute/wiki/Local-Database) section. Additionally all words outside of the dictionary are ignored when getting the average embedding.

### 4. Output
If the embedding is being generated for a website then the embedding will be saved in a binary file, with the path specified by the callee. If the embedding is for a query vector then the vector should be returned via a pointer to a list of floats.