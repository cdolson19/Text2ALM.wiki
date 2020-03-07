Once `LTH` and `Stanford CoreNLP` have been downloaded, instances of their http servers must start running. These servers can run locally or on a remote server. The file paths in the following instructions assumes the resources will run locally and are in the package structure outlined here.

## Starting up Stanford CoreNLP
1) Navigate into the `resources\stanford-corenlp-*` folder.
2) Run the command:
```
java -mx4g -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9001 -timeout 45000
```
**NOTICE:** The port number (9001 in this instance) can change, but must match the same port value as the `CORE_NLP_PORT` listed in Text2ALM's `config.py` file.

***

## Starting up LTH
1) Navigate into the `resources\srl-*` folder via a second window.
2) Run the command:
```
sh run_http_server.sh 8071 '/home/resources/models/eng/'
```
**NOTICE:** The port number (8071 in this instance) can change, but must match the same value as the `LTH_PORT` listed in Text2ALM's `config.py` file. Also, the file path ('/home/resources/models/eng/') must be the path to the CoNLL2009 models. This command also assumes that you have replaced the `run_http_server.sh` script as outlined in [System Setup](https://github.com/cdolson19/Text2ALM/wiki/Initial-System-Setup).

***

Assuming the package structures are set up correctly and the port numbers are available, `Stanford CoreNLP` and `LTH` should both be running now and available for `Text2ALM` to use.

**Instances of `Stanford CoreNLP` and `LTH` need to be running anytime `Text2ALM` is used.**