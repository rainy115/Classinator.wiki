![alt](url)## System Architecture

Classinator is a web-based scheduling assistant designed to help George Mason University students organize academic assignments, personal commitments, and semester course planning. The system combines two primary components, the Assignment Manager and Course Planner, with an AI assistant named Claudia.
The application uses Next.js and React for its frontend interface. The Assignment Manager provides a centralized calendar for managing assignments and personal events, while the Course Planner focuses on helping students organize future semester schedules. A database is planned to store assignment information, calendar events, and course planning data.

## Main Components

### 1. Assignment Manager
The Assignment Manager allows students to view and organize academic assignments, deadlines, and personal events in one calendar. Users can manually add events, edit existing entries, mark assignments as complete, and eventually import assignment information from Canvas using .ics files.
### 2. Database
The database will store information about assignments, personal events, course schedules, deadlines, and completion statuses. Both the Assignment Manager and Course Planner will use this stored information to maintain consistent scheduling data across the application.
### 3. Claudia AI Assistant
Claudia is the planned AI assistant responsible for helping students prioritize their assignments and manage their workload. It will use assignment information such as deadlines, difficulty, priority, and existing calendar commitments to provide scheduling recommendations.
### 4. Course Planner
The Course Planner will help students create semester schedules based on their degree requirements, completed courses, prerequisites, and scheduling preferences. Students will be able to compare possible schedules and organize courses into a semester plan.

## Component Interactions

The Assignment Manager and Course Planner are designed to work together through shared scheduling information. Courses selected through the Course Planner can eventually be added to the student's calendar, allowing them to view classes alongside assignments and personal events. The database will provide shared storage for these components, while Claudia will use relevant assignment and calendar information to recommend which tasks students should prioritize. For the current sprint, development focuses on the Assignment Manager's user interface. Features such as database persistence, AI recommendations, and full integration between components are planned for later development.



<img width="1130" height="954" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/14995731-362e-4abb-8103-b45e0769eef6" />
