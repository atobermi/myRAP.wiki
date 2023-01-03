### Naming Convention Generate 

| **RAP Layer**          |  **Artefacts**           | **Artefact Names**                                       |     
|:---------------------- |:------------------------ |:-------------------------------------------------------- |
| **Business Object**    |                          |                                                          |                        
|                        |  **Data Model**          |  Data Definition Name:   **`ZRAP100_R_TravelTP_###`**    |
|                        |                          |  Alias Name:             **`Travel`**                    |   
|                        |  **Behavior**            |  Implementation Class:   **`ZRAP100_BP_TravelTP_###`**   |
|                        |                          |  Draft Table Name:       **`ZRAP100_DTRAV###`**          |
| **Service Projection** (BO Projection)  |         |  Name:                   **`ZRAP100_C_TravelTP_###`**    |   
| **Business Services**  |                          |                                                          |          
|                        |  **Service Definition**  |  Name:         **`ZRAP100_UI_Travel_###`**               |
|                        |  **Service Binding**     |  Name:         **`ZRAP100_UI_Travel_O4_###`**            |
|                        |                          |  Binding Type: **`OData V4 - UI`**                       |


ZMOB_R_?_TP  alias ?
ZMOB_BP_?_TP
?_DRFT
ZMOB_C_?_TP
ZMOB_UI_?
ZMOB_UI_?_04

@UI.headerInfo:{ typeName: 'Material', typeNamePlural: 'Materials' }
 
define view ZZIMaterial
  as select from mara
  association [0..*] to I_MaterialText  as _Text          
              on $projection.Material = _Text.Material
{
      @Search.defaultSearchElement: true
      @Search.fuzzinessThreshold: 0.8
      @Search.ranking: #HIGH
      @ObjectModel.text.association: '_Text'
 
      @UI.lineItem: [{position: 10 }]
      @UI.selectionField: [{position: 10 }]
      @UI.textArrangement: #TEXT_SEPARATE
  key matnr as Material,
      _Text,




 