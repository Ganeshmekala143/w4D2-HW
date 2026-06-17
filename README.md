# w4D2-HW

CREATE DATABASE PlacementManagementSystem; 
USE PlacementManagementSystem; 
CREATE TABLE Departments ( 
dept_id INT PRIMARY KEY, 
dept_name VARCHAR(50) 
); 
CREATE TABLE Students ( 
student_id INT PRIMARY KEY, 
student_name VARCHAR(50), 
email VARCHAR(100), 
phone VARCHAR(15), 
dept_id INT, 
FOREIGN KEY (dept_id) REFERENCES Departments(dept_id) 
); 
CREATE TABLE Companies ( 
company_id INT PRIMARY KEY, 
company_name VARCHAR(100), 
location VARCHAR(100), 
contact_email VARCHAR(100) 
); 
CREATE TABLE Job_Openings ( 
job_id INT PRIMARY KEY, 
company_id INT, 
job_title VARCHAR(100), 
salary DECIMAL(10,2), 
location VARCHAR(100), 
FOREIGN KEY (company_id) REFERENCES Companies(company_id) 
); 
CREATE TABLE Placements ( 
placement_id INT PRIMARY KEY, 
student_id INT, 
company_id INT, 
job_id INT, 
placement_date DATE, 
FOREIGN KEY (student_id) REFERENCES Students(student_id), 
FOREIGN KEY (company_id) REFERENCES Companies(company_id), 
FOREIGN KEY (job_id) REFERENCES Job_Openings(job_id) 
); 
INSERT INTO Departments VALUES 
(101, 'CSE'), 
(102, 'ECE'), 
(103, 'EEE'), 
(104, 'Mechanical'), 
(105, 'Civil'); 
INSERT INTO Students VALUES 
(1, 'Saran', 'saran@gmail.com', '9876543210', 101), 
(2, 'Priya', 'priya@gmail.com', '9876543211', 102), 
(3, 'Ravi', 'ravi@gmail.com', '9876543212', 103), 
(4, 'Meena', 'meena@gmail.com', '9876543213', 104), 
(5, 'Kumar', 'kumar@gmail.com', '9876543214', 105); 
INSERT INTO Companies VALUES 
(201, 'TCS', 'Chennai', 'hr@tcs.com'), 
(202, 'Infosys', 'Bangalore', 'hr@infosys.com'), 
(203, 'Wipro', 'Hyderabad', 'hr@wipro.com'), 
(204, 'Tech Mahindra', 'Pune', 'hr@techm.com'), 
(205, 'HCL', 'Noida', 'hr@hcl.com'); 
INSERT INTO Job_Openings VALUES 
(301, 201, 'Software Engineer', 450000, 'Chennai'), 
(302, 202, 'System Analyst', 500000, 'Bangalore'), 
(303, 203, 'Network Engineer', 400000, 'Hyderabad'), 
(304, 204, 'Data Analyst', 550000, 'Pune'), 
(305, 205, 'Web Developer', 480000, 'Noida'); 
INSERT INTO Placements VALUES 
(401, 1, 201, 301, '2026-03-15'), 
(402, 2, 202, 302, '2026-03-20'), 
(403, 3, 203, 303, '2026-03-25'), 
(404, 4, 204, 304, '2026-03-30'), 
(405, 5, 205, 305, '2026-04-05'); 
SELECT * FROM Departments; 
SELECT * FROM Students; 
SELECT * FROM Companies; 
SELECT * FROM Job_Openings; 
SELECT * FROM Placements; 
SELECT s.student_name, d.dept_name, c.company_name, j.job_title, j.salary, p.placement_date 
FROM Students s 
JOIN Departments d ON s.dept_id = d.dept_id 
JOIN Placements p ON s.student_id = p.student_id 
JOIN Companies c ON p.company_id = c.company_id 
JOIN Job_Openings j ON p.job_id = j.job_id; 
SELECT company_name, COUNT(student_id) AS total_placed 
FROM Placements p 
JOIN Companies c ON p.company_id = c.company_id 
GROUP BY company_name; 
SELECT dept_name, COUNT(student_id) AS placed_students 
FROM Placements p 
JOIN Students s ON p.student_id = s.student_id 
JOIN Departments d ON s.dept_id = d.dept_id 
GROUP BY dept_name; 
CREATE VIEW PlacementSummary AS 
SELECT s.student_name, d.dept_name, c.company_name, j.job_title, j.salary, p.placement_date 
FROM Students s 
JOIN Departments d ON s.dept_id = d.dept_id 
JOIN Placements p ON s.student_id = p.student_id 
JOIN Companies c ON p.company_id = c.company_id 
JOIN Job_Openings j ON p.job_id = j.job_id; 
SELECT * FROM PlacementSummary; 
CREATE PROCEDURE GetPlacedStudentsByDept(IN deptName VARCHAR(50)) 
BEGIN 
SELECT s.student_name, c.company_name, j.job_title, j.salary 
FROM Students s 
JOIN Departments d ON s.dept_id = d.dept_id 
JOIN Placements p ON s.student_id = p.student_id 
JOIN Companies c ON p.company_id = c.company_id 
JOIN Job_Openings j ON p.job_id = j.job_id 
WHERE d.dept_name = deptName; 
END; 
CALL GetPlacedStudentsByDept('CSE'); 
CREATE TRIGGER AfterPlacementInsert 
AFTER INSERT ON Placements 
FOR EACH ROW 
BEGIN 
INSERT INTO Job_Openings (job_id, company_id, job_title, salary, location) 
VALUES (NEW.job_id, NEW.company_id, 'Position Filled', 0, 'Closed'); 
END; 
SELECT c.company_name, AVG(j.salary) AS avg_salary 
FROM Job_Openings j 
JOIN Companies c ON j.company_id = c.company_id 
GROUP BY c.company_name; 
SELECT s.student_name, j.job_title, j.salary 
FROM Students s 
JOIN Placements p ON s.student_id = p.student_id 
JOIN Job_Openings j ON p.job_id = j.job_id 
WHERE j.salary > 450000; 
SELECT dept_name, MAX(j.salary) AS highest_salary 
FROM Placements p 
JOIN Students s ON p.student_id = s.student_id 
JOIN Departments d ON s.dept_id = d.dept_id 
JOIN Job_Openings j ON p.job_id = j.job_id 
GROUP BY dept_name; 
