

##  Links SAP Standard Documentation

- [ABAP BTP](https://help.sap.com/docs/BTP/65de2977205c403bbc107264b8eccf4b/6a2c1ab5a31b4ed9a2ce17a5329e1dd8.html) - SAP Business Technology Platform
- [ABAP REST](https://help.sap.com/docs/BTP/923180ddb98240829d935862025004d6/289477a81eec4d4e84c0302fb6835035.html) - ABAP RESTful ApplicationProgramming Model
- [Optimistic Concurrency Control](https://help.sap.com/docs/BTP/923180ddb98240829d935862025004d6/41d72e9f31964082a7e7189f832010c3.html) - SAP Help
- [Naming](https://help.sap.com/docs/ABAP_PLATFORM_NEW/fc4c71aa50014fd1b43721701471913d/8b8f9d8f3cb948b2841d6045a255e503.html) - Naming Conventions for Development Objects
- [Text](https://help.sap.com/docs/SAP_NETWEAVER_750/cc0c305d2fab47bd808adcad3ca7ee9d/24ef468aef1e4b6ea91ece7c49f41b65.html) - Getting Text Using Foreign Key Associations

### RAP
- [blog links](https://blogs.sap.com/2019/10/25/getting-started-with-the-abap-restful-programming-model/) - Getting Started with the ABAP RESTful Application Programming Model (RAP)
- [community](https://community.sap.com/topics/abap/rap) - Modern ABAP Development with the ABAP RESTful Application Programming Model (RAP)
- [ABAP KeyWord Docu](https://help.sap.com/doc/abapdocu_cp_index_htm/CLOUD/en-US/index.htm?file=abenabap_for_rap_bos.htm) - ABAP for RAP Business Objects

### RAP workshops
- [rap100 et al](https://github.com/SAP-samples/abap-platform-rap-workshops)
- [blog](https://developers.sap.com/tutorials/abap-environment-behavior-action.html) - Enhance Behavior With Action and Validation

### Concepts
- [Behavior](https://intelira.tech/2022/09/12/business-object-behavior-abap-restful-application-programming-model-on-premise/) Business Object Behavior @ ABAP RESTful Application Programming Model (On-Premise)

### CDS
- [CDS Development User Guide](https://help.sap.com/docs/BTP/f859579898c7494dbe2449bb7f278dcc/4ed1f2e06e391014adc9fffe4e204223.html?locale=en-US)

### ABAP
- [ABAP CheatSheets](https://github.com/SAP-samples/abap-cheat-sheets)

### examples
- [SAP Samples](https://github.com/topics/abap-environment) - abap environment in github & sap samples ...
- [Fiori](https://github.com/SAP-samples/fiori-elements-feature-showcase/blob/main/README.md) - SAP Fiori elements for OData V4 Feature Showcase

### learning
- [Learn](https://help.sap.com/learning-journeys/49047e7668844d419ccee567923a475e) - SAP BTP, ABAP Environment
- [managed bo example](https://github.com/SAP-samples/abap-platform-rap-workshops/blob/main/rap1xx/rap100/exercises/ex1/readme.md)
- [conf](https://www.clouddna.at/sapui5-fiori/sap-fiori-elements-abapconf/) - SAP Fiori Elements ABAPConf 2021 Report – CDS Tipps Tricks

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
