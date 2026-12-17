CAMPUSORBIT MVP – ANDROID APK BUILDER

WHAT IS INCLUDED
- Admin, Teacher and Student demo login
- Student punch in / punch out
- Admin/Teacher task creation and assignment to a student
- Student task submission (students cannot create tasks)
- Admin attendance overview
- Announcement feed
- Responsive dark mobile interface

DEMO LOGIN
Admin: admin / admin123
Teacher: teacher1 / teacher123
Student: student1 / 123
Student 2: student2 / 223

IMPORTANT LIMITATION
This is a demonstration MVP. It stores data locally on the device using browser localStorage.
It does NOT synchronize data across different phones or users. Do not use it for real student records.
The credentials are demo-only and are not secure production authentication.
Firebase/cloud synchronization, server-side role enforcement, assessments and full timetable are not included in this MVP.

HOW TO BUILD APK FOR FREE WITH GITHUB ACTIONS
1. Create a GitHub account and a new repository named CampusOrbit.
2. Extract this ZIP on your computer.
3. Upload all extracted files and folders to the ROOT of the repository.
   IMPORTANT: Include the hidden .github folder and its workflows/build-apk.yml file.
4. Commit the files to the main branch.
5. Open the repository's Actions tab.
6. Select "Build CampusOrbit Android APK".
7. Click "Run workflow" if it has not started automatically.
8. Wait for the workflow to finish successfully.
9. Open the completed workflow run and download the artifact named CampusOrbit-debug-apk.
10. Extract the downloaded artifact ZIP. It contains app-debug.apk.
11. Transfer app-debug.apk to your Android phone and install it.
   If prompted, allow installation from this source.

If GitHub reports an error, open the failed workflow run, copy the error log, and ask for help.
