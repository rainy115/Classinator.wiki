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
![Allison Storyboard](https://raw.githubusercontent.com/rainy115/Classinator/main/Allison_Storyboard.png)

### User Story 1.2 – Anoushka: Editing Deadlines
![Anoushka Storyboard](https://raw.githubusercontent.com/rainy115/Classinator/main/Anoushka_Storyboard.png)

### User Story 1.3 – Shiv: Importing Canvas Assignments
![Shiv Storyboard](https://raw.githubusercontent.com/rainy115/Classinator/main/Shiv_Storyboard.png)

### User Story 1.4 – Ricky: Managing Academic and Personal Events
![Ricky Storyboard](https://raw.githubusercontent.com/rainy115/Classinator/main/Ricky_Storyboard.png)

### User Story 1.5 – Neil: Editing and Deleting Events
![Neil Storyboard](https://raw.githubusercontent.com/rainy115/Classinator/main/Neil_Storyboard.png)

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