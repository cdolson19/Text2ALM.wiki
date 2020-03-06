# External Resources To Download
Text2ALM requires two additional systems to be downloaded and set up prior to use: **LTH** and **StanfordCoreNLP**.

***

## Downloading LTH
1) Download "srl-4.31.tgz" from the mate-tools Google Code repository.  [Found Here](https://code.google.com/archive/p/mate-tools/downloads?page=1)

2) Unzip the .tgz file into a 'resources' folder.

3) Go back to the same Google Code repository and download the following models:
    -  CoNLL2009-ST-English-ALL.anna-3.3.srl-4.1.srl.model
    -  CoNLL2009-ST-English-ALL.anna-3.3.parser.model
    -  CoNLL2009-ST-English-ALL.anna-3.3.postagger.model
    -  CoNLL2009-ST-English-ALL.anna-3.3.lemmatizer.model

4)  Add these to the 'resources' folder under the following package structure:
    `Resources/models/eng/*.model`

***

## Downloading StanfordCoreNLP
1) Download Stanford CoreNLP version 3.9.2 from the Stanford CoreNLP's site.  [Found Here](https://stanfordnlp.github.io/CoreNLP/history.html)

2) Unzip the .zip file into the 'resources' folder.

## Final Package Structure
After all these steps, you should have the following package structure:
- resources
    - srl-*
    - models
        - eng
            - CoNLL2009-ST-English-ALL.anna-3.3.srl-4.1.srl.model
            - CoNLL2009-ST-English-ALL.anna-3.3.parser.model
            - CoNLL2009-ST-English-ALL.anna-3.3.postagger.model
            - CoNLL2009-ST-English-ALL.anna-3.3.lemmatizer.model
    - stanford-corenlp-*

***

## Update LTH Script
To help make the system easier to run, overwrite the contents of `srl-*/scripts/run_http_server.sh` with the contents in `Text2ALM/run_http_server.sh`