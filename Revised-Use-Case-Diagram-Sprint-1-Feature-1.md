
# Classinator Revised Use Case Diagram -- Sprint 1 Just for Feature 1
<img width="2260" alt="Copy of Blank diagram" src="https://github.com/user-attachments/assets/41b31c6e-b629-4327-baa8-0e91a884798c" />

## Description of the Diagram

# Classinator Use Case Diagram

## Description of the Diagram

The use case diagram represents **Feature 1: Assignment Manager** of Classinator, an application designed to help George Mason University students organize and manage their academic workload. The Assignment Manager allows students to import calendar information, manually enter calendar blocks, view upcoming tasks, and manage existing assignments and events.

The diagram shows how students interact with Classinator to maintain their calendars through imported `.ics` files and manually entered information. It also represents interactions with external systems, including Canvas and third-party assignment websites, which provide assignment information.

### Actors

- **Students:** The primary users of the Assignment Manager. They import calendar blocks, manually enter events and assignments, edit calendar information, view tasks due, and mark assignments as complete.
- **Canvas:** An external learning management system that provides course information and assignment details. Students can obtain calendar information from Canvas for import into Classinator.
- **Professors/Instructors:** Create and distribute assignments and establish deadlines through external course platforms.
- **Third-Party Assignment Sites:** External websites that may provide additional assignment information for students to enter into Classinator.

## Use Case Descriptions

### Assignment Manager and Calendar

**1. Import Calendar Blocks**

Allows students to import existing calendar information into Classinator. Students can upload `.ics` files containing events, assignments, and deadlines. Classinator processes the imported information and adds the corresponding calendar blocks to the student's calendar.

**2. Upload `.ics` File**

Allows students to upload an iCalendar (`.ics`) file containing calendar events and assignment information. Classinator reads the file and retrieves relevant information to populate the student's calendar.

**3. Manual Entry of Blocks on the Calendar**

Allows students to manually create calendar blocks for events and responsibilities that are not imported automatically. Students can enter information such as event names, dates, times, and other relevant details. These blocks can represent personal events, courses, and additional assignments.

**4. Personal Events**

Allows students to manually add personal commitments, such as appointments, work shifts, and extracurricular activities. Classinator includes these events in the calendar so students can keep track of responsibilities outside their coursework.

**5. Courses**

Allows students to add course information and class meeting times to their calendar. This helps students view their academic schedules alongside assignments and personal commitments.

**6. Additional Assignments**

Allows students to manually enter assignments that are missing from their imported calendar or obtained from third-party assignment websites. Students can add relevant assignment information and deadlines so these assignments can be managed alongside their other calendar blocks.

**7. Edit the Calendar**

Allows students to manage and modify existing calendar information. Students can edit assignment details, update or delete calendar blocks, and mark assignments as complete. Changes are saved so the calendar reflects the student's current schedule and assignment progress.

**8. View Tasks Due**

Allows students to view upcoming assignments and tasks with their corresponding deadlines. This helps students keep track of outstanding work and identify which assignments need attention.

**9. Editing Assignment Details**

Allows students to modify information associated with existing assignments, such as assignment names, descriptions, due dates, and other relevant details. This ensures assignment information remains accurate when requirements or deadlines change.

**10. Update/Delete Blocks**

Allows students to modify or remove existing calendar blocks when their schedules change or an event is no longer needed. Students can update event information or delete unnecessary blocks. Changes are saved to keep the calendar current.

**11. Mark an Assignment Complete**

Allows students to mark assignments as completed after finishing them. Classinator updates the assignment's completion status so students can distinguish completed assignments from outstanding tasks.

**12. Save Calendar Changes**

Allows Classinator to save modifications made to the calendar, including newly added blocks, edited assignment details, updated events, deleted blocks, and assignment completion statuses. This ensures changes are retained when students leave or revisit the calendar.

### External Assignment Management

**13. Assigning Work**

Represents professors and instructors creating and distributing assignments through external learning management systems, such as Canvas. Assignment creation and distribution occur outside Classinator. Students can use the information provided through these platforms to populate their calendars.

## Relationships Between Use Cases

**Include (`<<include>>`):** An include relationship represents behavior that is required as part of another use case.

- **Manual Entry of Blocks on the Calendar** includes **Save Calendar Changes** because manually entered calendar blocks must be saved to retain the information.
- **Update/Delete Blocks** includes **Save Calendar Changes** because modifications and deletions must be saved to update the calendar.

**Extend (`<<extend>>`):** An extend relationship represents optional or conditional behavior that adds functionality to another use case.

- **Mark an Assignment Complete** extends **View Tasks Due** because students can optionally mark an assignment as complete while viewing their outstanding tasks.

These relationships distinguish required system behavior from optional functionality and clarify how the Assignment Manager's different use cases work together to help students organize their assignments, events, and academic schedules.