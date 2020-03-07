		c. To run lth:
			i. Open PuTTY
				1) Host Name: leelavati.ist.unomaha.edu
				2) Click "Open"
				3) Log in on PuTTY with your credentials to the lab computer
				4) Go to the LTH folder: (cd srl-20131216/)
				5) Run command to start server instance:
 sh run_http_server.sh 8071 '/home/ylierler/text2ALM/models/eng/
		d. To run CoreNLP
			i. Open another PuTTY session
				1) Host Name: leelavati.ist.unomaha.edu
				2) Click "Open"
				3) Log in on PuTTY with your credentials to the lab computer
				4) Go to the CoreNLP folder: (cd stanford-corenlp-full-2018-10-05/)
				5) Run command to start server instance:
java -mx4g -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9001 -timeout 45000