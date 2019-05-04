## N3 Rules:
Examples of rules to be used with a machine reasoner that can consume [OWL Full](https://www.w3.org/TR/2004/REC-owl-features-20040210) in full [Notation3](http://www.w3.org/TeamSubmission/n3/) (N3) syntax.    
## Machine Reasoning:
### E.g. the EYE reasoner:  
https://github.com/josd/eye  
http://eulersharp.sourceforge.net/  
https://sourceforge.net/projects/eulersharp/files/eulersharp/  
### Basic command example for EYE:
    eye			  # call the machine reasoner  
    			  # one or more options can be used, e.g.  
    --nope		          # option for output without a proof
    --traditional	          # option for N3 syntax, e.g. @prefix instead of PREFIX  
    			  # data references can be added:  
    .../rdf-data.ttl	  # ref. to one or more RDF data sets expressed in Turtle syntax (.ttl, subset of N3); .ttl can be replaced by .n3  
    .../owl-ontology.ttl      # ref. to one or more OWL ontologies expressed in OWL Full or lesser sublanguage, using all possible elements of RDF/S-OWL ontologies  
    .../rule.n3		  # ref. to one or more N3-rules; EYE is a 'stateless' reasoner, meaning that all inferencing formalisms have to be fed to it  
    		          # output as a pass OR an N3-query:  
    --pass		          # output deductive closure: all the stated and inferred triples except the rules 
    --pass-all		  # output deductive closure plus rules  
    --query		          # output filtered with filter rules  
    >			  # output can be written to a file
    .../result.n3		  # result file