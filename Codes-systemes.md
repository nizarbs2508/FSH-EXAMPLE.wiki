## Systèmes codes locaux  

CodeSystem: LymphNodeCS  
Id:         lymph-node-cs  
Title:     "Lymph node code system"  
Description: "Lymph node terms that could not be found in standard sources such as SNOMED CT."    
\* ^url =  http://terminology.hl7.org/CodeSystem/lymphnodes  
\* #LN_AX_L1  
    "Level 1 Axillary Lymph Nodes"  
    "Level 1 is the bottom level, below the lower edge of the pectoralis minor muscle."  
\* #LN_Ax_L2  
    "Level 2 Axillary Lymph Nodes"  
    "Level II is lying underneath the pectoralis minor muscle."  
\* #LN_Ax_L3  
    "Level 3 Axillary Lymph Nodes"  
    "Level III is above the pectoralis minor muscle."  
\* #LN_Neck_IA  
    "Level IA (Submental) neck node"  
    "Lymph nodes within the triangular boundary of the anterior belly of the digastric muscles and the hyoid bone"  
\* #LN_Neck_IB  
    "Level IB (Submandibular) neck node"  
    "Lymph nodes within the boundaries of the anterior and posterior bellies of the digastric muscles, the stylohyoid muscle, and the body of the   mandible"  
   
Instance: Lymph-nodes  
InstanceOf: BodyStructure  
\* patient = Reference(adam-everyman)  
\* location = LymphNodeCS#LN_Neck_IA "Level IA (Submental) neck node"  
\* morphology = http://snomed.info/sct#40225001 "Cystic lymphangioma (morphologic abnormality)"    
  
Instance: adam-everyman  
InstanceOf: Patient  
Description: "Example of Patient"  
\* name.family = "Everyman"  
\* name.given[0] = "Adam"  
\* gender = #male  
\* birthDate = "1962-02-05"  
  
## PS: Il faut remplacer le point devant chaque attribut par *  
  
[![precedent.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/left.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Alias)
[![suivant.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/right.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Extensions)

