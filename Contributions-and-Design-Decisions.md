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


Sequence Diagram:

<img width="800"  alt="Assignment-Add" src="https://github.com/user-attachments/assets/29b71615-1b70-4e82-ba11-92fd13c20465" />

Sequence Diagram:
<img width="800" alt="Assignment-Edit" src="https://github.com/user-attachments/assets/2e180ac9-e58c-418e-9e5f-7e165427ad55" />


### Allison Tran
- Conceptual Class Diagram:
<img width="800" height="600" alt="Deliverable 04_ Layered Architecture (1)" src="https://github.com/user-attachments/assets/8c3d8bc3-8a1d-40cd-a954-2654cef9bce2" />

- Detailed Class Diagram:

- Sequence Diagram:
<img width="800" height="600" alt="sequence1" src="https://github.com/user-attachments/assets/8588ad26-a80a-4ba8-bea7-a6670934d398" />

- Sequence Diagram:
<img width="800" height="600" alt="sequence2" src="https://github.com/user-attachments/assets/097268fe-79d4-4b11-983c-04c91e814004" />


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
- Detailed Class Diagram:
- Sequence Diagram:
- Sequence Diagram:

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



