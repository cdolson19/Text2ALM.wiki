## Text2ALM System

1) Clone this repository

2) Or download the [.zip file](https://github.com/cdolson19/Text2ALM/archive/master.zip) and unzip the file.

### System Requirements

Text2ALM requires python 3. (This system was developed with Python version 3.6)

Download required libraries by going to the Text2ALM folder and running
`pip install -r requirements.txt`

Download NLTK data by running the python command:
```
import nltk
nltk.download('punkt')
nltk.download('verbnet3')
```

***

## External Resources
Text2ALM requires two additional systems to be downloaded and set up prior to use: **LTH** and **StanfordCoreNLP**.

### Downloading LTH
1) Download "srl-4.31.tgz" from the mate-tools Google Code repository.  [Found Here](https://code.google.com/archive/p/mate-tools/downloads?page=1)

2) Unzip the .tgz file into a 'resources' folder.

3) Go back to the same Google Code repository and download the following models:
    -  CoNLL2009-ST-English-ALL.anna-3.3.srl-4.1.srl.model
    -  CoNLL2009-ST-English-ALL.anna-3.3.parser.model
    -  CoNLL2009-ST-English-ALL.anna-3.3.postagger.model
    -  CoNLL2009-ST-English-ALL.anna-3.3.lemmatizer.model

4)  Add these to the 'resources' folder under the following package structure:
    `Resources/models/eng/*.model`

5)  Rename `CoNLL2009-ST-English-ALL.anna-3.3.srl-4.1.srl.model` to `CoNLL2009-ST-English-ALL.anna-3.3.srl.model`

### Downloading StanfordCoreNLP

1) Download Stanford CoreNLP version 3.9.2 from the Stanford CoreNLP's site.  [Found Here](https://stanfordnlp.github.io/CoreNLP/history.html)

2) Unzip the .zip file into the 'resources' folder.

### Final Package Structure
After all these steps, you should have the following package structure:
- resources
    - srl-*
    - models
        - eng
            - CoNLL2009-ST-English-ALL.anna-3.3.srl.model
            - CoNLL2009-ST-English-ALL.anna-3.3.parser.model
            - CoNLL2009-ST-English-ALL.anna-3.3.postagger.model
            - CoNLL2009-ST-English-ALL.anna-3.3.lemmatizer.model
    - stanford-corenlp-*

### Update LTH Script
To help make the system easier to run, overwrite the contents of `srl-*/scripts/run_http_server.sh` with the contents in `Text2ALM/run_http_server.sh`