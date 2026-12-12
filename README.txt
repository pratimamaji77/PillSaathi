PILLSAATHI 4.0
==============

HOW TO RUN
1. Extract this ZIP into a folder named PillSaathi_4.
2. Keep index.html, style.css and script.js together in the same folder.
3. Double-click index.html. It opens in your browser.
4. Add medicines and dose times from the dashboard.

FILES
- index.html: page structure
- style.css: design and responsive layout
- script.js: medicine logic, schedule, history, profile and local storage

FEATURES
- Dashboard with medicine counts and daily progress
- Add, edit and delete medicines
- Multiple daily dose times (Morning/Afternoon/Evening/Night)
- Mark doses as taken and decrement stock
- Low-stock/refill alerts
- Search and stock filters
- Daily schedule
- Dose history and CSV export
- Profile stored locally
- Dark mode
- Browser notifications while the page is open and permission is granted

IMPORTANT
This is a frontend project/demo. Data is stored in this browser using localStorage.
It does not provide real user accounts, cloud backup, cross-device sync, or guaranteed
background reminders after the browser is closed. Browser notifications depend on
browser permission and the page being open. Follow the medicine instructions given
by a qualified healthcare professional; PillSaathi is only a tracking aid.

DATA COMPATIBILITY
The JavaScript keeps the existing localStorage keys pillMedicines and pillHistory
and migrates older medicine records that used a single "time" field.
