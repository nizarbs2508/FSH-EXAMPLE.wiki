## Extensions complexes  
  
Extension: RadiationDoseDelivered  
Id:        radiation-dose-delivered  
Title:     "Radiotherapy Dose Delivered"  
Description: "Dose delivered to a body structure divided into a number of fractional doses. This extension is used on Procedure resource."  
* insert ExtensionContext(Procedure)  
* extension contains  
    bodyStructure 1..1 MS and  
    totalDoseDelivered 0..1 MS and  
    fractionsDelivered 0..1 MS  
* extension[bodyStructure].value[x] only Reference(BodyStructure)  
* extension[totalDoseDelivered].value[x] only Quantity  
* extension[totalDoseDelivered].valueQuantity = UCUM#cGy  
* extension[fractionsDelivered].value[x] only unsignedInt  