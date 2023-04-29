The general procedure of getting embeddings involves taking a weighted average of all the words in a given text. The following steps are followed by the Deroute search engine to create embeddings:
1. Pre process text
2. Generate term frequencies
3. Get embedding
3. Output

### 1. Pre process data
To normalize the text all non-ascii, non-letter and stop words are removed from the text. Additionally all text is lowercased and trimmed of empty lines. Most of the parsing is achieved using the native C++ regex library. Here is a list of the stopwords removed from the text:
```
"a","about","above","after","again","against","all","am","an","and","any","are","arent","as","at","be","because","been","before","being","below","between","both","but","by","cant","cannot","could","couldnt","did","didnt","do","does","doesnt","doing","dont","down","during","each","few","for","from","further","had","hadnt","has","hasnt","have","havent","having","he","hed","hes","her","here","heres","hers","herself","him","himself","his","how","hows","i","id","ill","im","ive","if","in","into","is","isnt","it","its","itself","lets","me","more","most","mustnt","my","myself","no","nor","not","of","off","on","once","only","or","other","ought","our","ours","ourselves","out","over","own","same","shant","she","shed","shell","shes","should","shouldnt","so","some","such","than","that","thats","the","their","theirs","them","themselves","then","there","theres","these","they","theyd","theyll","theyre","theyve","this","those","through","to","too","under","until","up","very","was","wasnt","we","wed","well","were","weve","were","werent","what","whats","when","whens","where","wheres","which","while","who","whos","whom","why","whys","with","wont","would","wouldnt","you","youd","youll","youre","youve","your","yours","yourself","yourselves"
```

### 2. Generate term frequencies
Before getting the embeddings each unique word in the text must receive a weight in the form of its term frequency. This is achieved through the `term_frequency` datastructure. Additionally weights deemed too large are clipped down in order to prevent large texts with a large amount of common words from being pulled too close to a single word.
```cpp
class term_frequency{
    private:
        std::unordered_map<std::string, int> term_map;     
        int n_terms;                                        
        int outlier;

    public:
        term_frequency(const std::string& text);
        ~term_frequency();
       void TF_Vector(Vector& svec,const std::string& text); 
};
```
### 3. Get embeddings
After determining the term frequency weight for each word in the text, an average weighted embedding is calculated for all the words in the text. This embedding is then L2 normalized. Deroute retrieves word embeddings using the learned dictionary discussed in the [local database](https://github.com/olin-feist/Deroute/wiki/Local-Database) section. Additionally all words outside of the dictionary are ignored when getting the average embedding.

### 4. Output
If the embedding is being generated for a website then the embedding will be saved in a binary file, with the path specified by the callee. If the embedding is for a query vector then the vector should be returned via a pointer to a list of floats.