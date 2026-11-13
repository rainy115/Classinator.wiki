## Contributions

Describe how the work was distributed for development purposes and mention who implemented each piece and based on which design documents and their source code. If multiple people have worked on one piece, document the % of contribution of each member with respect to that piece.

### Anoushka Chavan + Allison Tran -- Add/Edit Assignment (50% each):
- Collaborated on assignment functionality, including assignment classes, the assignment form, creating and editing assignments, and frequency scheduling.
- Anoushka created 4 design diagrams for Add/Edit Assignment.

### Allison Tran + Anoushka Chavan -- Tasks Due View (50% each):
- Collaborated on the Tasks Due View
- Allison adapted and reused Anoushka's assignment implementation to support task display, sorting assignments by due date, and marking assignments as complete.
- Allison created 4 design diagrams for Task Due View.

### Shiv Kumar -- Calendar View 
- Implemented calendar classes and calendar interactions.
- Added functionality to display assignments and personal events on the calendar.
- [add implemented features + corresponding design documents]

### Neil Raji John -- Add/Edit Events
- Implemented event classes and the event form.
- Added functionality for creating and editing personal events.
- [add implemented features + corresponding design documents]

### Ricky Paul -- Timeline View
- Implemented timeline classes.
- [add implemented features]
- Created 4 design diagrams for Timeline View.


## Design Decisions
Each team member provides at least 4 design diagrams and implements them. Another team member must verify and approve them once in the repo. The points are awarded only if the code runs, and it is consistent with its design. Not adhering to software quality principles will cause deductions.
- Single Responsibility: Each component and class should have one primary responsibility. For example, the Calendar View handles displaying scheduled assignments and events, while assignment-related functionality handles creating and editing assignments.
- Separation of Concerns: Classinator separates the user interface, application logic, and data persistence into three architectural layers. React components handle user interactions, the application layer handles scheduling operations and validation, and MongoDB stores application data.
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

- Detailed Class Diagram:
<img width="900" alt="detailed-class" src="https://github.com/user-attachments/assets/cda50815-2121-4ac5-98a4-b3f4df9649c0" />


- Sequence Diagram:
<img width="900" alt="sequence1" src="https://github.com/user-attachments/assets/524b8eff-886e-4680-bb0d-7325c9826c9f" />

- Sequence Diagram:
<img width="900" alt="sequence2" src="https://github.com/user-attachments/assets/dff02a62-a716-4dd0-8d69-2679aa33db6b" />


### Shiv Kumar
- Conceptual Class Diagram:
<img width="1536" height="1024" alt="Shiv Kumar Assigmenment Relationsips" src="https://github.com/user-attachments/assets/339f4dc2-8ed5-43f3-9de3-c9ad01a07789" />
- Detailed Class Diagram:
<img width="1672" height="941" alt="Shiv Kumar Calendar UML Diagram" src="https://github.com/user-attachments/assets/f4c12d56-910e-4d53-9d3a-2dbda763f8a3" />
- Sequence Diagram:
<img width="1536" height="1024" alt="Shiv Kumar Loading UML " src="https://github.com/user-attachments/assets/be73d582-78d4-49a1-95c5-a1becd7a8d59" />
- Sequence Diagram:
<img width="1536" height="1024" alt="Shiv Kumar Adding Event UML" src="https://github.com/user-attachments/assets/6a3ac47e-7aa5-4102-88cd-69dd3ead3c75" />



### Neil Raji John
- Conceptual Class Diagram:
<img width="1312" height="1000" alt="IMG_4238" src="https://github.com/user-attachments/assets/b754370c-e344-4183-b8e4-0cd9b6430c29" />

- Detailed Class Diagram:
<img width="900" height="1000" alt="IMG_4255" src="https://github.com/user-attachments/assets/023b2456-7c19-41ca-be5f-fc1d44f5dbea" />

- Sequence Diagram:
<img width="1800" height="600" alt="IMG_9510" src="https://github.com/user-attachments/assets/63784a82-2b11-48a3-8ed8-8cba75332a65" />

- Sequence Diagram:
<img width="1800" height="600" alt="fourth" src="https://github.com/user-attachments/assets/02cb4faa-4255-4d48-a41b-353251d64635" />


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
* Assignment creation and editing
* Assignment validation and updates
* Frequency scheduling
* Event creation and editing
* Calendar and timeline data processing
* Task sorting and completion status

### 4.3 Persistence Layer

The persistence layer is responsible for storing and retrieving application data so that scheduling information remains available across sessions.

Database: MongoDB

Store Information:
* Assignments: Assignment titles, descriptions, due dates, associated courses, frequency settings, and completion status
* Events: Event titles, descriptions, dates, times, and other event details
* User information: Any user-related information stored by the application



