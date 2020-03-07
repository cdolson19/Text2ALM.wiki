# External Systems

Once `LTH` and `Stanford CoreNLP` have been downloaded, instances of their http servers must be running to use Text2ALM. These servers can run locally or on a remote server. The file paths in the following instructions assumes the resources will run locally and are in the package structure outlined here.

## Starting up Stanford CoreNLP
1) Navigate into the `resources\stanford-corenlp-*` folder.
2) Run the command:
```
java -mx4g -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9001 -timeout 45000
```
**NOTICE:** The port number (9001 in this instance) can change.

## Starting up LTH
1) Navigate into the `resources\srl-*` folder via a second window.
2) Run the command:
```
sh run_http_server.sh 8071 '/home/resources/models/eng/'
```
**NOTICE:** The port number (8071 in this instance) can change. Also, the file path ('/home/resources/models/eng/') must be the path to the CoNLL2009 models. This command also assumes that you have replaced the `run_http_server.sh` script as outlined in [System Setup](https://github.com/cdolson19/Text2ALM/wiki/Initial-System-Setup).

***

Assuming the package structures are set up correctly and the port numbers are available, `Stanford CoreNLP` and `LTH` should both be running now and available for `Text2ALM` to use.

**Instances of `Stanford CoreNLP` and `LTH` need to be running anytime `Text2ALM` is used.**

***

# Text2ALM

Text2ALM's config file needs to be updated to point to the instances of `Stanford CoreNLP` and `LTH`.

1) Open the `config.py` file.

2) The `CORE_NLP_PORT` value must match the port used for `CoreNLP`. 

3) The 'CORE_NLP_HOST' address must match the address hosting 'CoreNLP'. For example, this can be your IP address, such as `http://<IP_Address>`.

4) The `LTH_PORT` value must match the port used for 'LTH'.

5) The 'LTH_HOST' address must match the address hosting 'LTH'. For example, this can be your IP address, such as `http://<IP_Address>:{LTH_PORT}/parse`.

***

Once this preliminary work is complete, Text2ALM can execute the commands provided in [Text2ALM Commands](https://github.com/cdolson19/Text2ALM/wiki/Text2ALM-Commands).
