# Exam Scheduler

**SE302 Principles of Software Engineering – Section 1, Team 3**
Tuana Yağmur · Umut Kanpalta · Orhan User · Eljan Abbasli

Exam Scheduler is a Windows desktop application that creates exam schedules for the Student Affairs Office. It keeps the courses, students, classrooms, the exam period and the schedule in one place, checks every input file before it is used, and makes sure that every schedule follows the scheduling rules.

![Schedule screen](images/schedule.png)

## Download

**Latest release:** [Exam Scheduler 1.0.0](https://github.com/tuanayagmur/SE302-Project-Team3/releases/tag/v1.0.0)

The release has two files:
- `ExamScheduler-Setup-1.0.0.exe`: the setup file (recommended).
- `ExamScheduler-Portable-1.0.0.zip`: the portable version, no installation needed.

## Features

- **Data import with checks:** courses, students, attendance lists, exam durations, classrooms and invigilators are read from text files. The program checks each file, shows every error with its line number and saves nothing if the file has problems.
- **Exam period:** the exam days, the days without exams (weekends, holidays) and the time slots of a day.
- **Automatic schedule:** the program checks if a schedule is possible, creates it in the background and shows it as a calendar. A big exam is split into several classrooms.
- **Different views:** the schedule can be seen by day, by classroom, by course or by student, with a search box.
- **Manual changes:** drag an exam to another time slot or change its classrooms. Every move is checked against all rules, and a move that breaks a rule is rejected.
- **Outdated schedule:** if the data changes after a schedule was created, the program finds only the exams that no longer fit and places them again.
- **Invigilators:** if an invigilator list is imported, invigilators are assigned to the classrooms.
- **Export:** CSV files, PDF file or printing.
- **Local data:** everything is saved in a local SQLite database, so no internet connection is needed.

### Scheduling rules

These rules are always kept:
- Each exam is in exactly one time slot, and the slot is at least as long as the exam.
- A student never has two exams at the same time.
- A student has at most two exams on one day and no exams in consecutive time slots of the same day.
- Every student of an exam has a seat.
- A classroom has one exam at a time, with at least the changeover time between two exams.
- An unavailable classroom is not used, and an exam that needs a feature (for example computers) only gets classrooms with that feature.

## Installation

The program runs on Windows 10 and Windows 11 (64-bit). Java does not have to be installed.

1. Download `ExamScheduler-Setup-1.0.0.exe` from the release page and double-click it.
   If Windows shows "Windows protected your PC", click **More info** and then **Run anyway**. The file is not signed with a paid certificate, so Windows does not know its publisher.
2. Click **Next**. You can keep the suggested folder or choose another one.
3. Choose whether a desktop shortcut should be created and click **Install**.
4. Click **Finish**.

The program is installed for the current user only, so administrator rights are not needed. Start it from **Start Menu > Exam Scheduler** or with the desktop shortcut.

**Without installing:** unzip `ExamScheduler-Portable-1.0.0.zip` and double-click `Exam Scheduler.exe` in the folder `Exam Scheduler`.

**Updating:** run the setup file of the new version; it replaces the old version.
**Uninstalling:** Settings > Apps > Installed apps > Exam Scheduler > Uninstall.

## How to use

The menu on the left opens the screens. The **Help** button at the bottom of the menu opens the full help with every screen, file format and error message.

The usual order of the work is **Data → Exam Period → Schedule → Export**.

### 1. Data

![Data screen](images/data.png)

Import the input files in this order, because a file can only use courses and students that were imported before:
1. Courses
2. Students
3. Attendance lists
4. Exam durations

Classrooms and invigilators (optional) can be imported at any time.

For each file, click **Import...** and choose the file. If the file has problems, the error table lists every problem with its row and reason; fix the file and import it again. If the file has no problems, click **Continue** and confirm to save it. Save each file before you import the next one.

### 2. Exam Period

![Exam Period screen](images/exam-period.png)

Enter the first and last day, the days without exams and the time slots of a day (for example 09:00-11:00, 11:30-13:30), then click **Save**.

### 3. Settings and Records (optional)

On the **Settings** screen you can change the changeover time, the default exam duration and the invigilator rules. Save the exam period first. On the **Records** screen you can view, add, change or delete courses, students, classrooms and invigilators, set a fixed time slot or the needed classroom features of a course, and mark classrooms or invigilators as unavailable.

### 4. Schedule

Open the **Schedule** screen and click **Generate**. If a schedule is not possible, the program shows the reasons, for example that a course has more students than the suitable classrooms have seats. Change the exam period, the settings or the data and try again.

Click an exam to see its classrooms, invigilators and students. Drag an exam to another cell of the calendar to move it. Use **View** to see the schedule by day, classroom, course or student.

### 5. Export

On the Schedule screen:
- **Export CSV** saves the schedule as CSV files that can be opened in Excel (the schedule, the exams of each student and, if invigilators were assigned, the duties of each invigilator).
- **Save as PDF** saves the schedule as a PDF file.
- **Print** sends the schedule to a printer.

![Export and print](images/export.png)

## Where the data is kept

All data is saved in `C:\Users\<your name>\ExamScheduler\exam_scheduler.db`. To make a backup, close the program and copy this file. Uninstalling the program does not delete it, so the data is still there after a reinstall.

## Building from the source code

Requirements: JDK 21 and Maven 3.9 or newer.

```
mvn clean javafx:run    # start the program
mvn test                # run the tests
```

The setup file is made by the GitHub Actions workflow **Windows setup file** with `jpackage`.

## Links

- Source code: [tuanayagmur/SE302-Project-Team3](https://github.com/tuanayagmur/SE302-Project-Team3)
- Releases: [v1.0.0](https://github.com/tuanayagmur/SE302-Project-Team3/releases/tag/v1.0.0)