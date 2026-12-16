# SkillForge

A Java Swing learning management application with dedicated workflows for students, instructors, and administrators. Users, courses, and progress are stored locally as JSON.

| Role | What to try |
| --- | --- |
| Student | Browse approved courses, enroll, open lessons, take quizzes, and track progress. |
| Instructor | Create courses, edit lessons, add quizzes, and review student progress. |
| Administrator | Review submitted courses and approve or reject them. |

## Run locally

Install JDK 21 and Maven. Build from the repository root and start the desktop application.

```sh
mvn package
java -jar target/skill-forge-1.0.0.jar
```

The first launch creates local data files with fictional demo users and courses. Each demo account uses the password `SkillForgeDemo21!`.

| Role | Username |
| --- | --- |
| Student | `demo_student` |
| Instructor | `demo_instructor` |
| Administrator | `demo_admin` |

Sign in as the student and open **Browse** to find **Concurrent Programming Basics**. Sign in as the administrator to review the pending course.

## Project structure

- `src/FrontEnd` contains the Swing screens.
- `src/Controller` connects the screens to the application services.
- `src/BackEnd` contains the course, quiz, enrollment, and persistence logic.
- `resources/demo` contains the fictional data used to initialize an empty checkout.

This is a desktop coursework demo. The generated `users.json` and `courses.json` files are local to the checkout.
