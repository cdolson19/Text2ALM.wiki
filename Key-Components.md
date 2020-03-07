# Key Components
## Text2DRS
The Text2DRS subsystem converts a given narrative text file to a discourse representation structure (DRS). 
This system identifies events in the narrative and represents the roles of the narrative's entities in the events. It does this by mapping events to their corresponding VerbNet classes and entities participating in the event to their corresponding VerbNet thematic roles. This system relies on Stanford CoreNLP, LTH, Semlink, and Verbnet.

## DRS2ALM
The DRS2ALM subsystem converts a DRS representation to an ALM system description. The ALM system description contains a theory defining the narrative's sorts and dependencies and a structure defining the narrative's event instances.

The following is an example ALM system description:
```
system description example
  theory example
    import run_51_3_2.run_51_3_2 from VN_class_library
    import get_13_5_1.get_13_5_1_1 from VN_class_library
    
    module example
      depends on run_51_3_2.run_51_3_2
    
      sort declarations
        john :: living_entity
        garage :: place
        football :: physical_object
        kitchen :: place
  
  structure example
    instances
      r1 in john
      r2 in garage
      r3 in football
      r4 in kitchen
      
      e1 in run_51_3_2
        vn_theme(r1) = true
        vn_location(r2) = true
        
      e2 in get_13_5_1_1
        vn_agent(r1) = true
        vn_theme(r3) = true
        
      e3 in run_51_3_2
        vn_theme(r1) = true
        vn_location(r4) = true
	
  temporal projection
  max steps 7
  history
    happened(e1, 0).
    happened(e2, 1).
    happened(e3, 2).
```

## CALM
Calm is an ALM implementation developed at Texas Tech University. The sytsem uses an ALM system description to produce an answer set of the system states.

## Stanford CoreNLP


## LTH SRL

