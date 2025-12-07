Student Result Management System (SRMS)

A complete Tkinter-based desktop application for managing courses, students, results, and reports.
This project is ideal for college projects, portfolio building, and learning GUI + database integration in Python.

Features
🔹 Dashboard

Total Courses

Total Students

Total Results

Live Digital Clock (Custom-designed using Pillow)

🔹 Course Management

Add new courses

Update course details

Delete courses

Search courses

🔹 Student Management

Add student details

Update / Delete student information

Search student records

🔹 Result Management

Add student marks

Calculate total & percentage

Store and update result info

🔹 Report Viewer

View all student results

Search by roll number or name

Simple and clean UI

🔹 Authentication System

Login window

Logout functionality

Technologies Used:
Component	=> Technology
GUI	Tkinter => (Python)
Image Processing =>	Pillow (PIL)
Database => SQLite3
Language => Python 3.x
Modules	tkinter, PIL, sqlite3, time, datetime, math

Project Structure
project/
│── images/
│   ├── logo_p.png
│   ├── bg.png
│   ├── c.png
│   └── clock_new.png
│
│── course.py
│── student.py
│── result.py
│── report.py
│── login.py
│── main.py  (this file)
│── rms.db
│── README.md


Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
2️⃣ Install Required Libraries
pip install pillow

(Tkinter and SQLite come pre-installed with Python.)

3️⃣ Run the Application
python main.py


Screenshots (Optional)

Add your GUI screenshots here.

![Dashboard](images/dashboard_sample.png)
![Login Window](images/login_sample.png)


How the Clock Works

The dashboard includes a custom analog clock, generated dynamically using:

ImageDraw for drawing hands

math for rotation

Saves updated clock images every second


Future Improvements

Export results to PDF

Dark mode UI

Add charts/graphs for student performance

Admin user roles


Contributing

Pull requests are welcome!
Feel free to open an issue for suggestions or bugs.

Contact

If you have any technical issues, feel free to reach out.

Developer: Mukesh Kumar
Email: (mukeshkumardharani58@gmail.com)

Show Your Support

If you like this project, please ⭐ the repo!