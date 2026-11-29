# University-Course-Reg-with-multiclass
University Course Registration System - OOP II C++ Project with multiclass and file manager .

A simple console program written in C++ that lets students register for courses and lets an admin manage courses and students.

## Features

**Student**
- View available courses and how many seats are left
- Register for a course
- Drop a course
- View your schedule
- Change your password

**Admin**
- View, add, update, and delete courses
- View all students
- Add a student (creates a profile and a login)
- Remove a student (deletes the profile, login, and registrations)

## Requirements

- A C++ compiler (g++ or clang++)
- `make`
  - Windows: MinGW, which provides `mingw32-make`
  - macOS/Linux: usually already installed, or install Xcode Command Line Tools

## Build and Run

Go to the project folder:

```bash
cd UniversityCourseRegistration
```

**macOS / Linux**
```bash
make
./app
```

**Windows (MinGW)**
```bash
mingw32-make
app.exe
```

To remove the built program:
```bash
make clean
```

## Demo Accounts

| Role    | ID         | Password |
|---------|------------|----------|
| Student | 20253623   | 1234     |
| Student | 20253633   | 2345     |
| Student | 20253657   | 3456     |
| Student | 20253638   | 4567     |
| Admin   | A1001      | admin123 |

> These passwords are for demonstration only. They are stored in plain text, so do not use real passwords.

## Data Files

The program saves all its data in plain text files in the same folder. Each line is one record, and fields are separated by `|`.

| File | Format | Example |
|------|--------|---------|
| `courses.txt` | `id\|title\|credits\|capacity` | `DS004\|Data Structures\|3\|20` |
| `registrations.txt` | `studentId\|courseId` | `20253623\|DS004` |
| `students.txt` | `id\|password` | `20253623\|1234` |
| `student_profiles.txt` | `id\|name\|major` | `20253623\|Hossain Md Niber\|Intelligence Computing` |

If `courses.txt` or `students.txt` does not exist when the program starts, it creates them with default data.

Do not use `|` inside titles, names, or passwords.

## Project Structure

```
UniversityCourseRegistration/
├── src/           # C++ source files
├── include/       # Header files
├── Makefile       # Build instructions
├── README.txt     # Detailed user guide
├── courses.txt    # Course data
├── students.txt   # Login data
├── student_profiles.txt
└── registrations.txt
```

## Known Limitations

- Passwords are not encrypted.
- Student schedules do not check for time conflicts.
- The program has no multi-user access; it runs in one terminal.

## License

Add a license here if you plan to share the project.
