
# University of Vert
## Student Management System

A web-based Student Management System developed to simplify and organize student and course management activities at the University of Vert.

This project is developed as part of the **IMS566 Individual Assignment**. It provides separate interfaces for administrators and students, allowing users to access relevant features based on their roles.

---

## 1. Project Overview

The University of Vert Student Management System is designed to provide a simple, user-friendly and responsive platform for managing student information and academic courses.

The system allows administrators to manage student records, monitor student statistics and maintain course information. Students can access their personal dashboard through the student interface.

The system uses HTML, CSS, JavaScript and Bootstrap 5 to create an interactive and responsive web application. Local Storage is used to simulate data storage and user authentication.

---

## 2. Project Objectives

The objectives of this project are:

- To develop a user-friendly Student Management System.
- To provide a centralized platform for managing student information.
- To simplify student and course management processes.
- To provide separate dashboards for administrators and students.
- To improve the accessibility and organization of academic information.
- To demonstrate the application of web development technologies.

---

## 3. System Features

### 3.1 User Authentication
- User login functionality.
- New user registration.
- Basic authentication using browser Local Storage.
- Role-based access for administrators and students.
- Logout functionality.

### 3.2 Admin Dashboard
- Overview of student statistics.
- Display total students.
- Display active and inactive students.
- Display total courses.
- Student enrolment and status visualizations.
- Recent student records.

### 3.3 Student Management
- View student records.
- Add new student information.
- Update existing student records.
- Delete student records.
- Monitor student status.

### 3.4 Course Management
- View available courses.
- Add course information.
- Edit existing course details.
- Delete course records.
- Manage course information and credit hours.

### 3.5 Student Dashboard
- Student-oriented dashboard interface.
- Display student information.
- Access relevant academic information.

---

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure of web pages |
| CSS3 | Website styling and layout |
| JavaScript | System functionality and interactivity |
| Bootstrap 5 | Responsive user interface |
| Bootstrap Icons | Interface icons |
| Chart.js | Dashboard data visualization |
| Google Fonts (Inter) | Typography |
| Local Storage | Simulated data storage and authentication |
| Visual Studio Code | Development environment |
| GitHub | Source code hosting and version control |

---

## 5. Project Structure

```text
UNIVERSITY-OF-VERT-STUDENT-MANAGEMENT-SYSTEM/
│
├── admin-dashboard.html
├── student-dashboard.html
├── students.html
├── courses.html
├── login.html
├── register.html
├── logout.html
│
├── css/
│   └── style.css
│
├── js/
│   └── app.js
│
└── README.md
```

---

## 6. System Design

The system provides two main user interfaces:

**Administrator Interface**
- Admin Dashboard
- Manage Students
- Manage Courses
- Logout

**Student Interface**
- Student Dashboard
- View relevant student information
- Logout

The interfaces are designed with a consistent visual appearance to provide a better user experience.

---

## 7. Data Storage

This project uses the browser's Local Storage to store and retrieve application data.

The following Local Storage keys are used:

| Local Storage Key | Description |
|---|---|
| `gc_accounts` | Stores registered user accounts |
| `gc_current_user` | Stores the currently logged-in user |
| `gc_students` | Stores student information |
| `gc_courses` | Stores course information |

**Note:** Local Storage is used for demonstration purposes. The system does not currently use a centralized database server.

---

## 8. Installation and Setup

Follow these steps to run the project locally.

### Step 1: Clone the Repository

Open your terminal or command prompt and enter:

```bash
git clone https://github.com/2026120991/INDIVIDUAL-ASSIGNMENT-UNIVERSITY-OF-VERT-STUDENT-MANAGEMENT-SYSTEM-.git
```

### Step 2: Open the Project Folder

```bash
cd INDIVIDUAL-ASSIGNMENT-UNIVERSITY-OF-VERT-STUDENT-MANAGEMENT-SYSTEM-
```

### Step 3: Open in Visual Studio Code

```bash
code .
```

### Step 4: Run the Application

1. Open the project folder in Visual Studio Code.
2. Locate `login.html`.
3. Right-click the file.
4. Select **Open with Live Server**.
5. The application will open in your default browser.

Alternatively, open `login.html` directly in a web browser.

---

## 9. System Requirements

- Operating System: Windows, macOS or Linux.
- Web Browser: Google Chrome, Microsoft Edge, Safari or Firefox.
- Code Editor: Visual Studio Code (recommended).
- Internet Connection: Required for external Bootstrap, Google Fonts, Bootstrap Icons and Chart.js resources.

---

## 10. Limitations

The current version of the system has several limitations:

- Data is stored using browser Local Storage.
- Data is not synchronized between different devices or browsers.
- Authentication is simulated and is not suitable for production security.
- No centralized database is implemented.
- The system is developed primarily for educational and demonstration purposes.

---

## 11. Future Improvements

The system can be improved through the following enhancements:

- Integration with MySQL or another relational database.
- Implementation of secure user authentication.
- Development of a backend using PHP.
- Addition of student attendance management.
- Implementation of course enrolment functionality.
- Generation of student academic reports.
- Improved data security and user access control.

---

## 12. Author

**Project:** University of Vert - Student Management System

**Course:** IMS566 - Individual Assignment

**Institution:** Universiti Teknologi MARA (UiTM)

**Project Type:** Web-Based Application

---

## 13. Acknowledgement

This project was developed for academic purposes as part of the IMS566 Individual Assignment. It provides practical experience in applying web development concepts, designing user interfaces, implementing JavaScript functionality and managing application data using browser Local Storage.

---

© 2026 University of Vert. All Rights Reserved.
