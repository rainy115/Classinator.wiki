# Feature 1: Add, Edit, and Mark Calendar Events as Complete

## Feature Overview
Classinator's calendar management feature allows students to manage assignments, deadlines, and personal commitments in one centralized calendar. Students can add, edit, and delete events, keeping their schedules accurate when plans change. The storyboard also illustrates Canvas `.ics` importing as an optional supporting capability.

## Simple User Workflow

**Before Classinator:** Students rely on separate applications such as Canvas, calendar apps, and notes to organize assignments and personal commitments. Leads to manually entered deadlines, outdated schedules, and missed assignments.

**Step 1: Add Assignments:** Students open Classinator's calendar, click Add Assignment, enter assignment name, due date, and time, then hit save. The calendar displays the new assignment.

**Step 2: Import Assignments:** Students can select a Canvas `.ics` calendar file through the import interface and click the Import Assignments button. The imported deadlines then appear in the calendar.

**Step 3: Add Personal Events:** Students select Add Event, enter event information, then hit save. Personal commitments appear alongside academic assignments.

**Step 4: Edit Deadlines and Events:** Students select an existing calendar item, update its information, and click Save Changes. The calendar displays the updated details.

**Step 5: Delete Events:** Students open an event's details and hit Delete Event. The event is removed from the calendar.

**After Classinator:** Students can view their academic deadlines and personal commitments together, reducing the need to use multiple scheduling tools.

## Individual User Storyboards

### User Story 1.1 – Allison: Adding Assignments
<img width="512" height="149" alt="Storyboard_Allison" src="https://github.com/user-attachments/assets/327ed5a7-851c-4886-94b9-3006f1d6bb49" />


### User Story 1.2 – Anoushka: Editing Deadlines
<img width="512" height="376" alt="Storyboard_Anoushka" src="https://github.com/user-attachments/assets/13104a9b-6181-41aa-85da-2c3cbb6a94d4" />

### User Story 1.3 – Shiv: Importing Canvas Assignments
<img width="512" height="391" alt="Storyboard_Shiv" src="https://github.com/user-attachments/assets/f26f2b68-84b0-4fc1-a538-feb5412d558f" />


### User Story 1.4 – Ricky: Managing Academic and Personal Events
<img width="512" height="300" alt="Storyboard_Ricky" src="https://github.com/user-attachments/assets/e36c3ef2-80f1-4b57-ae88-16de3a54ff29" />

### User Story 1.5 – Neil: Editing and Deleting Events
<img width="512" alt="Storyboard_Neil" src="https://github.com/user-attachments/assets/a1500d83-a6ba-48e8-89ff-b55186d050d4" />

### Additional Boards:

<img width="512" height="434" alt="Storyboard_Event" src="https://github.com/user-attachments/assets/dffddc70-f5df-425c-ad25-25931cd38a8f" />
<img width="512" height="434" alt="Storyboard_assignment" src="https://github.com/user-attachments/assets/07844426-f533-4e90-8a28-135af50a7f92" />


## Interface Inputs and System Feedback

| User Action | Interface Element | System Feedback |
|---|---|---|
| Add assignment | New Assignment form | Assignment shows up in the calendar |
| Import deadlines | File picker and Import Assignments button | Imported assignments show up in the calendar |
| Add personal event | New Event form | Personal event shows up alongside assignments |
| Edit assignment/event | Edit form and Save Changes button | Calendar updates information |
| Delete event | Delete Event button | Event is removed from calendar |

## Relationship to Feature 1
These five storyboards show how Classinator helps students keep their calendars organized. Adding, editing, and deleting events share the same interface and database. The combined workflows show the feature's expected user interactions and provide a reference for implementation during the sprint.

[View Feature 1 and its sub-issues](https://github.com/rainy115/Classinator/issues/5)