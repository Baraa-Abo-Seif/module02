Moving Planner

HOW TO USE IT

1. Open the app:
   Double-click index.html to open it in your web browser.
   No installation or internet connection is required.

2. Countdown:
   The countdown displays the time remaining until the move.
   The deadline is 35 days after the first opening, at 8:00 AM.
   It updates automatically every second and keeps the same
   deadline when the page is reopened.

3. Add tasks:
   Enter a task in the Moving Checklist input box and click
   the + Add button.

4. Complete tasks:
   Click the checkbox next to a task to mark it as completed.
   Click it again to mark the task as incomplete.

5. Delete tasks:
   Click the X button next to a task to delete it.

6. Track progress:
   The progress bar and percentage automatically update when
   tasks are added, completed, uncompleted, or deleted.

7. Save tasks:
   Tasks are automatically saved in browser localStorage.
   They remain available after closing and reopening the
   app in the same browser on the same device.


WHAT I HAD TO ASK THE AI TO FIX

1. CSS and UI:
   Fixed the CSS universal selector typo from "- {" to "* {".
   This ensures box-sizing, margin, and padding apply properly
   to all elements.

2. Offline functionality:
   Removed external dependencies, including online fonts,
   libraries, CDNs, and external scripts. The app works
   offline by opening the HTML file directly in a browser.

3. Countdown:
   Fixed the countdown calculation to use a single deadline
   35 days after the first opening at 8:00 AM local time.
   Saved the deadline in localStorage to prevent it from
   restarting or drifting when the page is reopened.

4. Task persistence:
   Added localStorage to save tasks and their completion
   states so they remain available after reopening the app.

5. Task management and progress:
   Fixed adding, completing, uncompleting, and deleting tasks.
   Made the progress bar and percentage update immediately
   after every change.

6. Responsive mobile design:
   Improved the layout for phones and narrow browser windows.
   Prevented horizontal overflow and task text clipping.

7. Browser compatibility:
   Kept the application self-contained in one HTML file
   without requiring a server or installation.
