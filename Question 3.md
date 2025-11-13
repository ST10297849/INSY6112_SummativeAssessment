Question 3



All code for question 3, labelelled and written out due to MySQL errors, unsure if code will run.



3.1) *Patients Table*



CREATE TABLE Patient (

&nbsp;   PatientID INT PRIMARY KEY,

&nbsp;   PatientName VARCHAR(50),

&nbsp;   PatientSurname VARCHAR(50),

&nbsp;   PatientDOB DATE

);



3.2) *Doctor Table*



CREATE TABLE Doctor (

&nbsp;   DoctorID INT PRIMARY KEY,

&nbsp;   DoctorName VARCHAR(50),

&nbsp;   DoctorSurname VARCHAR(50)

);



3.3) *Appointment Table*



CREATE TABLE Appointments (

&nbsp;   AppointmentID INT PRIMARY KEY,

&nbsp;   PatientID INT,

&nbsp;   DoctorID INT,

&nbsp;   AppointmentDate DATE,

&nbsp;   AppointmentTime TIME,

&nbsp;   AppointmentDuration INT,

&nbsp;   FOREIGN KEY (PatientID) REFERENCES Patient(PatientID),

&nbsp;   FOREIGN KEY (DoctorID) REFERENCES Doctor(DoctorID)

);



3.4) *Data*



*-Insert into Patient*

INSERT INTO Patient VALUES 

(1, 'Debbie', 'Theart', '1980-03-17'),

(2, 'Thomas', 'Duncan', '1976-08-12');



*-nsert into Doctor*

INSERT INTO Doctor VALUES 

(1, 'Zintle', 'Nukani'),

(2, 'Ravi', 'Maharaj');



*-Insert Appointments*

INSERT INTO Appointments VALUES

(1, 1, 2, '2025-01-15', '09:00', 15),

(2, 2, 2, '2025-01-18', '15:00', 30),

(3, 1, 1, '2025-01-20', '10:00', 15),

(4, 1, 2, '2025-01-21', '11:00', 15);



3.5) *Appointment Query*



FROM Appointments

WHERE AppointmentDate BETWEEN '2025-01-16' AND '2025-01-20';



3.6) *Patients Appointments in Descending Order*



*SELECT* 

    *P.PatientName,*

    *P.PatientSurname,*

    *COUNT(A.AppointmentID) AS TotalAppointments*

*FROM Patient P*

*JOIN Appointments A ON P.PatientID = A.PatientID*

*GROUP BY P.PatientID*

*ORDER BY TotalAppointments DESC;*



3.7) *Doctor 2 Patients*



CREATE VIEW Patients\_Doctor2 AS

SELECT 

&nbsp;   P.PatientName,

&nbsp;   P.PatientSurname

FROM Patient P

JOIN Appointments A ON P.PatientID = A.PatientID

WHERE A.DoctorID = 2

ORDER BY P.PatientSurname ASC;



