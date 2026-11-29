# University-Course-Reg-with-multiclass
University Course Registration System - OOP II C++ Project with multiclass and file manager .

# University Course Registration System

A C++14 command-line application for student course registration and basic
administration. It demonstrates object-oriented design and stores its records
in local text files.

## Features

- Student and administrator login
- Course registration, dropping courses, and viewing a student's schedule
- An 18-credit maximum, course capacity limits, meeting-time conflict checks,
  and prerequisite checks
- Administering students and courses
- Optional course meeting days/times and prerequisite lists
- Persistent student, course, registration, and completed-course records

## Build and run

Run commands from `UniversityCourseRegistration/`.

### Windows (MinGW)

```bat
mingw32-make
app.exe
```

### macOS or Linux

```sh
make
./app
```

The Makefile builds `app.exe` on Windows and `app` on macOS/Linux. Use
`make clean` to remove the generated executable.

## Demo credentials and security note

The repository includes synthetic demo accounts. Student passwords are stored
in plain text in `students.txt`, and the demo administrator password is
hard-coded in `AuthSystem`. These are classroom-demo choices, not secure
authentication. Do not use real passwords, student names, student IDs, or
other personal information with this sample application.

## Data files

All data files are UTF-8-compatible plain text using `|` as the field
separator. Repository copies use LF line endings; the application accepts LF
and CRLF (Windows text-mode writes may produce CRLF). Keep each record on one
line, and do not put `|`, CR, or LF characters inside fields. Existing legacy
course rows with four fields are accepted; newly saved course rows use six
fields.

| File | Fields |
| --- | --- |
| `student_profiles.txt` | `studentId|fullName|major` |
| `students.txt` | `studentId|plainTextPassword` |
| `courses.txt` | `courseId|title|credits|capacity|meeting|prerequisites` |
| `registrations.txt` | `studentId|courseId` |
| `completed_courses.txt` | `studentId|courseId` |

Course IDs use `C` followed by four digits (for example, `C0001`). A meeting is
`day,start,end` using `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`, or `Sun` and
24-hour `HH:MM` times; use `-` for no meeting. Prerequisites are comma-separated
course IDs, or `-` when there are none. Each prerequisite must already be
listed as completed for the student in `completed_courses.txt`. Administrators
maintain that file as `studentId|courseId` records. A blank existing
`courses.txt` intentionally means that there are no available courses; a
missing course file starts with the built-in demo courses.

## UML

See the [UML class diagram](UniversityCourseRegistration/UML_Class_Diagram.svg).
