## Contributions

Describe how the work was distributed for development purposes and mention who implemented each piece and based on which design documents and their source code. If multiple people have worked on one piece, document the % of contribution of each member with respect to that piece.


## Design Decisions
Each team member provides at least 4 design diagrams and implements them. Another team member must verify and approve them once in the repo. The points are awarded only if the code runs, and it is consistent with its design. Not adhering to software quality principles will cause deductions.
- Single Responsibility:
- Separation of Concerns: 
- Dependency Inversion: 

### Anoushka Chavan
- Conceptual Class Diagram:
<img width="800"   alt="Conceptual_class_diagram" src="https://github.com/user-attachments/assets/2082241c-9d73-4ad4-bebe-e49349ae045f" />

- Detailed Class Diagram:
<img width="800" alt="Detailed_class_diagram" src="https://github.com/user-attachments/assets/7e0379f2-565c-45c3-b06e-8cc8e9ea46cb" />

- Sequence Diagram:
<img width="800"  alt="Assignment-Add" src="https://github.com/user-attachments/assets/29b71615-1b70-4e82-ba11-92fd13c20465" />

- Sequence Diagram:
<img width="800" alt="Assignment-Edit" src="https://github.com/user-attachments/assets/2e180ac9-e58c-418e-9e5f-7e165427ad55" />


### Allison Tran
- Conceptual Class Diagram:
<img width="800" alt="Deliverable 04_ Layered Architecture (1)" src="https://github.com/user-attachments/assets/8c3d8bc3-8a1d-40cd-a954-2654cef9bce2" />
<img width="800" alt="Deliverable 04_ Conceptual Diagram" src="https://github.com/user-attachments/assets/76d10c0a-c882-46b3-8a2e-78b0e1b392db" />


- Detailed Class Diagram:
<img width="900" alt="detailed-class" src="https://github.com/user-attachments/assets/cda50815-2121-4ac5-98a4-b3f4df9649c0" />


- Sequence Diagram:
<img width="900" alt="sequence1" src="https://github.com/user-attachments/assets/524b8eff-886e-4680-bb0d-7325c9826c9f" />

- Sequence Diagram:
<img width="900" alt="sequence2" src="https://github.com/user-attachments/assets/dff02a62-a716-4dd0-8d69-2679aa33db6b" />


### Shiv Kumar
- Conceptual Class Diagram:
- Detailed Class Diagram:
- Sequence Diagram:
- Sequence Diagram:

### Neil Raji John
- Conceptual Class Diagram:
- Detailed Class Diagram:
- Sequence Diagram:
- Sequence Diagram:

### Ricky Paul
- Conceptual Class Diagram:
<img width="1000" height="400" alt="c1diagram" src="https://github.com/user-attachments/assets/d621da3b-772d-4130-9ff5-27f789d2359f" />

- Detailed Class Diagram:
<img width="1700" height="450" alt="d1diagram" src="https://github.com/user-attachments/assets/faec75d7-b44a-4169-87bd-a865e5857064" />

- Sequence Diagram:
<img width="1800" height="450" alt="s1diagram" src="https://github.com/user-attachments/assets/456aa4d4-f7b9-4b4c-a579-67361ecd3cde" />

- Sequence Diagram:
<img width="900" height="450" alt="s2diagram" src="https://github.com/user-attachments/assets/0b5dd7fc-dea5-45ad-9a72-49b04ed86e69" />


## Software Architecture
Classinator is designed around 3 architectural layers that separate user interactions, application behavior, and data storage.

### 4.1 User Interface Layer

The UI layer contains the React Components responsible for displaying information and receiving user input.

The primary components include the Calendar View, Add/Edit Assignment popup, Add/Edit Event popup, Tasks Due View, and Timeline View. These interfaces allow students to interact with their schedules without needing to directly manage the underlying application logic or stored data.

### 4.2 Application Layer

The Application layer is responsible for the business logic associated with scheduling and managing assignments and personal events.

This includes processing user requests, validating event and assignment information, handling creation and modification operations, and coordinating changes between the interface and the persistence layer.

Implemented application modules: 

### 4.3 Persistence Layer

The persistence layer is responsible for storing and retrieving application data so that scheduling information remains available across sessions.

Database: MongoDB

Store Information: 



