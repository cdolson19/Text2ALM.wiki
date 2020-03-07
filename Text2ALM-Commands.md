# Commands

## To Run Text2ALM:
```
python <path to CommandCenter.py> text2alm --input <path to txt narrative>
```

Ex)
```
python /Home/Text2ALM/CommandCenter.py text2alm --input /Home/Text2ALM/TestFiles/test1.txt
```

## Extra Features:

### To run bAbI Parser:
```
python <path to CommandCenter.py> babiparser --input <path to babi txt file>
```

Ex)
```
python /Home/Text2ALM/CommandCenter.py babiparser --input /Home/Text2ALM/TestFiles/BABI_Tests/tasks_1-20_v1-2/en/qa1_single-supporting-fact_test.txt
```

### To run bAbI Tests:
```
python <path to CommandCenter.py> babitests --input <BABI QA Task> --size <Number of narratives to process>
```

Ex)
```
python /Home/Text2ALM/CommandCenter.py babitests --input QA1 --size 1000
```

### To run VerbNetALMGenerator
```
python <path to CommandCenter.py> verbnetalmgenerator --input <verbnet page> --names theoryname.modulename
```

Ex)
```
python /Home/Text2ALM/CommandCenter.py verbnetalmgenerator --input https://verbs.colorado.edu/verb-index/vn3.3/vn/run-51.3.2.php --names run.run
```