# Commands

	3. To run:
		a. Via command line:
			python <path to CommandCenter.py> text2alm --input <path to txt narrative>
			
			Ex)
			python C:/Users/craig/Thesis/Text2ALMLocal/CommandCenter.py text2alm --input C:\Users\craig\Thesis\Text2ALMLocal\TestFiles\test1.txt
	4. Extra Features:
		a. To run bAbI Parser:
			python <path to CommandCenter.py> babiparser --input <path to babi txt file>
			
			Ex)
			python C:/Users/craig/Thesis/Text2ALMLocal/CommandCenter.py babiparser --input C:\Users\craig\Thesis\Text2ALMLocal\TestFiles\BABI_Tests\tasks_1-20_v1-2\en\qa1_single-supporting-fact_test.txt
		b. To run bAbI Tests:
			python <path to CommandCenter.py> babitests --input <BABI QA Task> --size <Number of narratives to process>
			
			Ex)
			python C:/Users/craig/Thesis/Text2ALMLocal/CommandCenter.py babitests --input QA1 --size 1000
		c. To run VerbNetALMGenerator
			python <path to CommandCenter.py> verbnetalmgenerator --input <verbnet page> --names theoryname.modulename
			
			Ex)
			python C:/Users/craig/Thesis/Text2ALMLocal/CommandCenter.py
 verbnetalmgenerator --input https://verbs.colorado.edu/verb-index/vn3.3/vn/run-51.3.2.php --names run.run