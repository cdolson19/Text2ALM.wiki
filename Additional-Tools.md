# Additional Tools

## Additional Subsystems in Text2ALM

### BABI Parser
The Facebook bAbI project contains a set of 20 tasks for testing text understanding and reasoning [https://research.fb.com/downloads/babi/]. The 20 QA bAbI tasks are used to train, test, and evaluate this system.

The BABI Parser is a subsystem that can parse an input text file of BABI tests and create text files per narrative that is in a format readable by the Text2ALM system.

### VerbNetALMGenerator
The VerbNetALMGenerator is a subsystem that parse a VerbNet class page and output a ALM Module template of the VerbNet class. This is used to expand the system's underlying knowledge base.