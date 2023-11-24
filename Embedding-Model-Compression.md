Due to the distributed nature of Deroute the native CBOW or Skipgram embedding models trained by tools such as FastText are too large to use, in order to use an embedding model they must be compressed. The model is compressed by reducing the overall dictionary size, using 16 bit floats and deprecating the use of subwords (only applicable to FastText Models). Additionally the model can be compressed by reducing the dimensionality of the vectors. The compression tool expects a .vec file with a format of:
```bash
<number of vectors> <dimensions>
<word> <float> <float> ... <float>
.
.
.
<word> <float> <float> ... <float>
```
## Usage
```bash
./compress <path to .vec> <output path>
```

## Output format
The output model/dictionary will be of the following format:
```bash
<number of vectors> <dimensions>
<word> <float16> <float16> ... <float16>
.
.
.
<word> <float16> <float16> ... <float16>
```
This new form of the model is no longer compatible with FastText but can still be used with the Deroute custom dictionary.