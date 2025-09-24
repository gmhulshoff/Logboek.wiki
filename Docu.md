``` mermaid
classDiagram
    PersonsCDB <|-- ScansCDB
    PersonsLDB <|-- ScansLDB
    namespace CDB {
      class PersonsCDB{
        int PersonPK
        string PersonID
        +PersonGUID(guid)
      }
      class ScansCDB {
        int ScanPK
        int Person
        int ScannedBy
        +ScanGUID(guid)
        +Operator(guid)
        +Client(guid)
      }
    }
    namespace LDB {
      class PersonsLDB{
        int PersonPK
        string PersonID
        +PersonGUID(guid)
      }
      class ScansLDB {
        int ScanPK
        int Person
        int ScannedBy
        +ScanGUID(guid)
        +Operator(guid)
        +Client(guid) 
      }
    }
```
```mermaid
flowchart TD
    A["Synchronizer"] --> B("NonUsers")
    B -- "**UpdateCentral**<br>_Guid, ScanDateTime_" --> C("Scans")
    B -- "**UpdateLocal**<br>_Guid,ScanDateTime_" --> C
    C -- "**UpdateCentral**<br>_Guid,ScanDateTime_" --> D("Roles")
    C -- "**UpdateLocal**<br>_Guid,ScanDateTime_" --> D
    D --> E("Audit trail")
    E --> F("`Users`")
    F --> H("End")
```