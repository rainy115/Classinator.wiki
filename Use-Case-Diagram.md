
<img width="4238" alt="Blank diagram (3)" src="https://github.com/user-attachments/assets/cc65202c-d805-4e6f-bd90-77e4cb57e4bb" />


# Classinator Use Case Diagram

## Description of the Diagram

The use case diagram represents Classinator, an AI-assisted scheduling application designed to help George Mason University students manage their academic workload and plan future semesters. The system combines an Assignment Manager, a Course Planner, and an AI assistant named Claudia.

The diagram shows how students interact with Classinator to manage assignments, maintain their calendars, prioritize their workload, and create semester plans. It also represents interactions with external systems, including Canvas and third-party assignment websites, which provide assignment information.

### Actors

- **Students:** The primary users of Classinator. They import assignments, add and edit calendar events, mark assignments complete, prioritize their workload, and plan future semesters.
- **Canvas:** An external learning management system that provides course assignments and deadlines that students can import into Classinator.
- **Professors/Instructors:** Create assignments and establish deadlines through external course platforms.
- **Third-Party Assignment Sites:** External websites that may provide additional assignment information for students to enter into Classinator.

## Use Case Descriptions

### Course Planner

**1. Generate Semester Schedule**

Allows students to generate possible semester schedules based on their degree requirements, completed coursework, prerequisites, course availability, and scheduling preferences. Students can review the generated schedules and select a plan that fits their needs.

**2. Provide Degree**

Allows students to specify their degree program or provide their degree requirements. Classinator uses this information to identify courses that may fulfill outstanding graduation requirements.

**3. List Preferred Courses**

Allows students to specify courses they are interested in taking. Classinator considers these preferences when generating semester schedules and recommending courses.

**4. Check Number of Schedules to Generate**

Allows students to specify how many possible semester schedules they want Classinator to generate. The system attempts to provide multiple viable alternatives for students to compare.

**5. Build Semester Plan and Rank Courses**

Allows students to organize potential courses into a semester plan. Classinator ranks courses based on degree requirements, completed coursework, prerequisites, interests, and scheduling preferences.

**6. Rank Courses Based on Preference, Requirements, and Schedule**

Evaluates and ranks available courses according to their relevance to degree progress, prerequisite eligibility, student preferences, and schedule compatibility. This helps students determine which courses best fit their academic goals.

**7. Choose Schedule**

Allows students to review generated semester schedules, compare course selections and meeting times, and select a preferred plan. Students can modify or save their selected schedule.

**8. Transfer Courses to Calendar**

Allows students to transfer finalized course selections and meeting times from their semester plan to the Assignment Manager calendar. This enables students to view their classes alongside assignments and personal commitments.

### Assignment Manager and Calendar

**9. Import Assignments**

Allows students to import assignment information and deadlines from Canvas into Classinator. The system processes the imported information and adds the resulting events to the student's calendar.

**10. Upload `.ics` File**

Allows students to upload an iCalendar file containing course events and assignment deadlines. Classinator processes the file to retrieve relevant event information for the calendar.

**11. Manual Entry of Events**

Allows students to manually add assignments, personal events, work commitments, and other obligations that are not imported automatically. The system saves these events and displays them on the calendar.

**12. Additional Assignments**

Allows students to enter assignments that are missing from their imported calendar or obtained from other course-related websites. These assignments can then be managed alongside other calendar events.

**13. Personal Events**

Allows students to add personal commitments, such as appointments, work shifts, and extracurricular activities. Classinator includes these events in the calendar to help students account for their responsibilities when planning their time.

**14. Courses**

Allows course information and meeting times to be represented on the student's calendar. This helps students view their classes alongside assignments and personal commitments.

**15. Edit the Calendar**

Allows students to modify existing calendar events when their information changes. Students can update event details, assignment information, deadlines, priorities, and notes to keep their calendars accurate.

**16. Change Assignment Deadlines**

Allows students to update assignment due dates when deadlines change. Classinator saves the updated information and reflects the changes in the calendar and assignment prioritization system.

**17. Mark an Assignment Complete**

Allows students to mark assignments as completed. Classinator records the completion status and updates the calendar and prioritized assignment list accordingly.

**18. Update/Delete Events**

Allows students to update or remove calendar events when their plans change or an event is no longer needed. Classinator saves the changes and refreshes the calendar to reflect the student's current schedule.

### Assignment Prioritization and Claudia

**19. Prioritize Assignments**

Allows students to identify which assignments deserve their attention first. Classinator evaluates available information, including deadlines, difficulty, importance, and estimated workload, to generate a prioritized list of assignments.

**20. Provide Deadlines**

Allows students to provide or maintain assignment due dates. Classinator uses deadline information to help determine assignment priority and identify upcoming work.

**21. Provide Assignment Data**

Allows students to provide additional information about assignments, such as difficulty, importance, estimated workload, and personal notes. Classinator uses this information to improve assignment rankings and recommendations.

**22. Compare Against Schedule**

Allows Classinator to compare assignments with existing classes, personal events, and other commitments. This helps students understand how their workload fits into their available time and plan when to complete assignments.

**23. Ask Claudia for Recommendations**

Allows students to ask Claudia, Classinator's AI assistant, for advice about assignment priorities and scheduling decisions. Claudia uses available assignment and calendar information to provide recommendations that help students manage their workload.

### External Assignment Management

**24. Assigning Work**

Represents instructors assigning coursework and making assignment information available through external course platforms. Students can access this information and import supported assignment details into Classinator. Assignment creation and distribution occur outside Classinator itself.

## Relationships Between Use Cases

**Include (`<<include>>`):** An include relationship represents behavior that is required as part of another use case.

- **Prioritize Assignments** includes **Compare Against Schedule** because the prioritization process considers existing commitments when helping students plan their workload.
- **Generate Semester Schedule** may include **Provide Degree** if students must supply degree information every time they generate a schedule.

**Extend (`<<extend>>`):** An extend relationship represents optional or conditional behavior that adds functionality to another use case.

- **Ask Claudia for Recommendations** extends **Prioritize Assignments** because students can request additional AI advice when they need help deciding what to work on first.
- **Transfer Courses to Calendar** extends **Choose Schedule** because students may optionally transfer their selected courses into the calendar after choosing a semester plan.

These relationships distinguish required system behavior from optional functionality and clarify how Classinator's different use cases work together to support students' academic planning and time management.
