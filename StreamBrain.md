Project description: To Do and Notes Application (StreamBrain) 
The application will allow users to more effectively establish, track and accomplish tasks and take related notes through the use of user specified time requirements for each individual step towards a goal. The application will make use of color changing text to assist the user in understanding how close to the specified deadline for the overall goal and/ or the individual step is in order to proactively engage the user with notetaking strategies and methods. The user will generate the inputs via a keyboard with future updates and integration supporting microphone and camera use as well as the associated data and file types included. The community may support additional features and extensions with a library of rated personalized tailored additions more specific to the individual or community. 

Problem addressing: Current note taking applications compartmentalize notes and to do lists into separate entities and are generally passive in nature. This application seeks to foster workflow and positive step tracking through the use of timelines for To-do's within a note that allows for the seamless integration of necessary elements which can be tailored based on user preference. The potential use of visualization aids to track progress such as tables, icons, bar charts, or other relevant features, and individual steps may be included depending on progress made from week to week. Similar to the core purpose of this application, annotations will be made according to the weekly requirements and thus added as models within the application development process. In short, the application will serve as a goal-oriented note-taking platform which allows users to accurately and proactively prioritize the steps necessary to complete what they are prioritizing with features such as color changing text and notification intervals set by the user. 

Platform: The current platform will be Android based utilizing the latest or most available version according to the requirements of the application with potential cross-platform support. This selection was made based on the availability of resources which are open source with supportive development resources available such as tutorials.

Front End: Utilizing the Android platform, languages included will be Kotlin, and XML layouts are primary with others, as necessary. The user interface UI will focus on responsive design in order to accommodate different screen sizes among Android devices. The progress of various notes and to-dos will support progress representations with color changing text as the key UI element.

Back End: Local data storage for such an application is most ideal through the use of Room Persistent Library (GeeksforGeeks, 2022) which will integrate with Kotlin. Future considerations will be given to a cloud-based backend and the necessary authentication for such remote access and storage.
Functionality
Users create main goals and the number of steps. Every goal/task has an overall deadline. Within each goal, each step can have its own deadline/time requirement.
Notes are generally associated with goals and steps.
text will dynamically change color based on proximity to deadlines. An example is green for ample time, yellow for approaching and red for critical or overdue.
Users will set customizable thresholds for color changes. 
Users will also specify notification intervals for goals and individual steps.


Design
 


Main Screen
Top Bar Application Title “StreamBrain,” Search Icon, Settings Icon
Main Area a list of active Goals with title overall deadline, a visual indicator such as a progress bar or color changing background, with a + symbol for quick adding of new goals/tasks
Bottom navigation bar icons include “Goals,” “Notes,” Calendar timeline view.
Goal detail screen: Top Bar has edit, share, and delete.
Goal overview: provides the goal description
Steps section: is a scrollable list of individual steps. Each step has a user specified title and deadline and a checkbox for completion, and a small icon to expand notes. A + for adding new steps.
Notes for goal section provides a dedicated area for general notes.
Step detail screen 
Top Bar Step title, related goal, and a back button
main includes notes for the step and option to link to existing notes.
notification settings provides fields for intervals for specific step/goal
new goal screen includes input fields for title, description, deadline, and additional notes.
setting screen provides general application settings, sound , theme, color-coding thresholds customization, and help/ about settings.





References
GeeksforGeeks. (2022, January 23). Introduction to Room Persistent Library in Android. https://www.geeksforgeeks.org/android/introduction-to-room-persistent-library-in-android/ 
Newton, C. (2023, August 24). Why note-taking apps don't make us smarter. Platformer. https://www.platformer.news/why-note-taking-apps-dont-make-us/ 
