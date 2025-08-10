# Bloodbank-database
SQL schema and sample data for Blood bank management system
/******************************************************
 bbdata.sql
 Sample Blood Bank database: schema + 20 sample rows per table
 Target: Microsoft SQL Server (T-SQL)
 Run in a fresh database. Example:
    CREATE DATABASE BloodBank;
    GO
    USE BloodBank;
    GO
******************************************************/

-- If you want, uncomment to create and switch to a fresh DB:
-- IF DB_ID('BloodBank') IS NULL CREATE DATABASE BloodBank; 
-- GO
-- USE BloodBank;
-- GO

/***** 1) Drop child tables first to allow re-run without FK errors *****/
DROP TABLE IF EXISTS BloodExpiryAlerts;
DROP TABLE IF EXISTS BloodCompatibility;
DROP TABLE IF EXISTS BloodTransfers;
DROP TABLE IF EXISTS Requests;
DROP TABLE IF EXISTS EmergencyRequests;
DROP TABLE IF EXISTS Appointments;
DROP TABLE IF EXISTS BloodCamps;
DROP TABLE IF EXISTS BloodTests;
DROP TABLE IF EXISTS DonorHistory;
DROP TABLE IF EXISTS Donations;
DROP TABLE IF EXISTS BloodStock;
DROP TABLE IF EXISTS Patients;
DROP TABLE IF EXISTS Donors;
DROP TABLE IF EXISTS Feedback;
DROP TABLE IF EXISTS Notifications;
DROP TABLE IF EXISTS Inventory;
DROP TABLE IF EXISTS BloodBankBranches;
DROP TABLE IF EXISTS UserAccounts;
DROP TABLE IF EXISTS AdminUsers;
-- (If your environment has other objects with same names, remove/rename them first)
/***** End drop *****/

--------------------------
-- 2) CREATE TABLES (in FK-safe order)
--------------------------

-- UserAccounts
CREATE TABLE UserAccounts (
    UserID INT IDENTITY(1,1) PRIMARY KEY,
    Username NVARCHAR(50) NOT NULL UNIQUE,
    PasswordHash NVARCHAR(255) NOT NULL,
    Role NVARCHAR(20) NOT NULL CHECK (Role IN ('Donor','Admin')),
    CreatedAt DATETIME DEFAULT GETDATE()
);

-- AdminUsers (independent admin staff)
CREATE TABLE AdminUsers (
    AdminID INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Email NVARCHAR(150) NOT NULL UNIQUE,
    PasswordHash NVARCHAR(255) NOT NULL,
    Role NVARCHAR(20) NOT NULL CHECK (Role IN ('Manager','Tech'))
);

-- Hospitals
CREATE TABLE Hospitals (
    HospitalID INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(150) NOT NULL,
    Contact NVARCHAR(30) NULL,
    Address NVARCHAR(255) NULL
);

-- Donors
CREATE TABLE Donors (
    DonorID INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Age INT NOT NULL CHECK (Age BETWEEN 18 AND 65),
    BloodGroup NVARCHAR(5) NOT NULL CHECK (BloodGroup IN ('A+','A-','B+','B-','AB+','AB-','O+','O-')),
    Contact NVARCHAR(20) NOT NULL UNIQUE,
    Address NVARCHAR(255) NULL,
    LastDonationDate DATE NULL,
    HealthStatus NVARCHAR(20) NOT NULL CHECK (HealthStatus IN ('Healthy','Unhealthy'))
);

-- Patients
CREATE TABLE Patients (
    PatientID INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Age INT NOT NULL,
    BloodGroup NVARCHAR(5) NOT NULL,
    HospitalID INT NOT NULL,
    Condition NVARCHAR(255) NULL,
    FOREIGN KEY (HospitalID) REFERENCES Hospitals(HospitalID)
);

-- BloodStock
CREATE TABLE BloodStock (
    StockID INT IDENTITY(1,1) PRIMARY KEY,
    BloodGroup NVARCHAR(5) NOT NULL,
    UnitsAvailable INT NOT NULL CHECK (UnitsAvailable >= 0),
    ExpiryDate DATE NOT NULL,
    CollectedDate DATE NOT NULL,
    Status NVARCHAR(20) NOT NULL DEFAULT 'Available'
);

-- Donations
CREATE TABLE Donations (
    DonationID INT IDENTITY(1,1) PRIMARY KEY,
    DonorID INT NOT NULL,
    BloodGroup NVARCHAR(5) NOT NULL,
    DonationDate DATE NOT NULL,
    UnitsDonated INT NOT NULL CHECK (UnitsDonated > 0),
    FOREIGN KEY (DonorID) REFERENCES Donors(DonorID)
);

-- DonorHistory (tracks past donations)
CREATE TABLE DonorHistory (
    HistoryID INT IDENTITY(1,1) PRIMARY KEY,
    DonorID INT NOT NULL,
    DonationDate DATE NOT NULL,
    UnitsDonated INT NOT NULL,
    HealthCheckStatus NVARCHAR(50) NOT NULL,
    FOREIGN KEY (DonorID) REFERENCES Donors(DonorID)
);

-- BloodTests
CREATE TABLE BloodTests (
    TestID INT IDENTITY(1,1) PRIMARY KEY,
    DonorID INT NOT NULL,
    TestDate DATE NOT NULL,
    Result NVARCHAR(20) NOT NULL CHECK (Result IN ('Pass','Fail')),
    Remarks NVARCHAR(255) NULL,
    FOREIGN KEY (DonorID) REFERENCES Donors(DonorID)
);

-- BloodCamps
CREATE TABLE BloodCamps (
    CampID INT IDENTITY(1,1) PRIMARY KEY,
    Location NVARCHAR(255) NOT NULL,
    Date DATE NOT NULL,
    Organizer NVARCHAR(150) NULL,
    TotalDonors INT NOT NULL DEFAULT 0
);

-- Appointments
CREATE TABLE Appointments (
    AppointmentID INT IDENTITY(1,1) PRIMARY KEY,
    DonorID INT NOT NULL,
    HospitalID INT NOT NULL,
    ScheduledDate DATE NOT NULL,
    Status NVARCHAR(20) NOT NULL CHECK (Status IN ('Scheduled','Completed','Cancelled')),
    FOREIGN KEY (DonorID) REFERENCES Donors(DonorID),
    FOREIGN KEY (HospitalID) REFERENCES Hospitals(HospitalID)
);

-- EmergencyRequests
CREATE TABLE EmergencyRequests (
    EmergencyID INT IDENTITY(1,1) PRIMARY KEY,
    HospitalID INT NOT NULL,
    BloodGroup NVARCHAR(5) NOT NULL,
    UnitsRequired INT NOT NULL,
    UrgencyLevel NVARCHAR(20) NOT NULL CHECK (UrgencyLevel IN ('Low','Medium','High')),
    FOREIGN KEY (HospitalID) REFERENCES Hospitals(HospitalID)
);

-- Requests (normal requests)
CREATE TABLE Requests (
    RequestID INT IDENTITY(1,1) PRIMARY KEY,
    HospitalID INT NOT NULL,
    BloodGroup NVARCHAR(5) NOT NULL,
    UnitsRequired INT NOT NULL,
    RequestDate DATE NOT NULL,
    Status NVARCHAR(20) NOT NULL CHECK (Status IN ('Pending','Completed','Cancelled')),
    FOREIGN KEY (HospitalID) REFERENCES Hospitals(HospitalID)
);

-- BloodTransfers
CREATE TABLE BloodTransfers (
    TransferID INT IDENTITY(1,1) PRIMARY KEY,
    StockID INT NOT NULL,
    HospitalID INT NOT NULL,
    PatientID INT NOT NULL,
    TransferDate DATE NOT NULL,
    UnitsTransferred INT NOT NULL,
    FOREIGN KEY (StockID) REFERENCES BloodStock(StockID),
    FOREIGN KEY (HospitalID) REFERENCES Hospitals(HospitalID),
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID)
);

-- BloodCompatibility
CREATE TABLE BloodCompatibility (
    BloodGroup NVARCHAR(5) PRIMARY KEY,
    CanDonateTo NVARCHAR(255) NOT NULL,
    CanReceiveFrom NVARCHAR(255) NOT NULL
);

-- BloodExpiryAlerts
CREATE TABLE BloodExpiryAlerts (
    AlertID INT IDENTITY(1,1) PRIMARY KEY,
    StockID INT NOT NULL,
    ExpiryDate DATE NOT NULL,
    NotificationSent BIT NOT NULL DEFAULT 0,
    FOREIGN KEY (StockID) REFERENCES BloodStock(StockID) ON DELETE CASCADE
);

-- BloodBankBranches
CREATE TABLE BloodBankBranches (
    BranchID INT IDENTITY(1,1) PRIMARY KEY,
    Location NVARCHAR(255) NOT NULL,
    ManagerName NVARCHAR(150) NOT NULL,
    TotalStock INT NOT NULL DEFAULT 0
);

-- Inventory
CREATE TABLE Inventory (
    ItemID INT IDENTITY(1,1) PRIMARY KEY,
    ItemName NVARCHAR(150) NOT NULL,
    QuantityAvailable INT NOT NULL CHECK (QuantityAvailable >= 0),
    LastUpdated DATE NOT NULL
);

-- Notifications
CREATE TABLE Notifications (
    NotificationID INT IDENTITY(1,1) PRIMARY KEY,
    UserID INT NOT NULL,
    Message NVARCHAR(MAX) NOT NULL,
    DateSent DATETIME NOT NULL DEFAULT GETDATE(),
    FOREIGN KEY (UserID) REFERENCES UserAccounts(UserID)
);

-- Feedback
CREATE TABLE Feedback (
    FeedbackID INT IDENTITY(1,1) PRIMARY KEY,
    UserID INT NOT NULL,
    Message NVARCHAR(MAX) NOT NULL,
    Rating INT NOT NULL CHECK (Rating BETWEEN 1 AND 5),
    FOREIGN KEY (UserID) REFERENCES UserAccounts(UserID)
);

--------------------------
-- 3) INSERT sample data (20 rows each). Use unique values to avoid constraint errors.
-- Note: We do not insert identity columns directly; DB will auto-generate IDs.
--------------------------

-- UserAccounts (20)
INSERT INTO UserAccounts (Username, PasswordHash, Role)
VALUES
('user1','pass1','Donor'),('user2','pass2','Admin'),('user3','pass3','Donor'),
('user4','pass4','Donor'),('user5','pass5','Admin'),('user6','pass6','Donor'),
('user7','pass7','Donor'),('user8','pass8','Admin'),('user9','pass9','Donor'),
('user10','pass10','Donor'),('user11','pass11','Admin'),('user12','pass12','Donor'),
('user13','pass13','Donor'),('user14','pass14','Admin'),('user15','pass15','Donor'),
('user16','pass16','Donor'),('user17','pass17','Admin'),('user18','pass18','Donor'),
('user19','pass19','Donor'),('user20','pass20','Admin');

-- AdminUsers (20)
INSERT INTO AdminUsers (Name, Email, PasswordHash, Role)
VALUES
('Admin 1','admin1@example.com','adminpass1','Manager'),
('Admin 2','admin2@example.com','adminpass2','Tech'),
('Admin 3','admin3@example.com','adminpass3','Manager'),
('Admin 4','admin4@example.com','adminpass4','Tech'),
('Admin 5','admin5@example.com','adminpass5','Manager'),
('Admin 6','admin6@example.com','adminpass6','Tech'),
('Admin 7','admin7@example.com','adminpass7','Manager'),
('Admin 8','admin8@example.com','adminpass8','Tech'),
('Admin 9','admin9@example.com','adminpass9','Manager'),
('Admin 10','admin10@example.com','adminpass10','Tech'),
('Admin 11','admin11@example.com','adminpass11','Manager'),
('Admin 12','admin12@example.com','adminpass12','Tech'),
('Admin 13','admin13@example.com','adminpass13','Manager'),
('Admin 14','admin14@example.com','adminpass14','Tech'),
('Admin 15','admin15@example.com','adminpass15','Manager'),
('Admin 16','admin16@example.com','adminpass16','Tech'),
('Admin 17','admin17@example.com','adminpass17','Manager'),
('Admin 18','admin18@example.com','adminpass18','Tech'),
('Admin 19','admin19@example.com','adminpass19','Manager'),
('Admin 20','admin20@example.com','adminpass20','Tech');

-- Hospitals (20)
INSERT INTO Hospitals (Name, Contact, Address)
VALUES
('Hospital A','2000000001','Address H1'),
('Hospital B','2000000002','Address H2'),
('Hospital C','2000000003','Address H3'),
('Hospital D','2000000004','Address H4'),
('Hospital E','2000000005','Address H5'),
('Hospital F','2000000006','Address H6'),
('Hospital G','2000000007','Address H7'),
('Hospital H','2000000008','Address H8'),
('Hospital I','2000000009','Address H9'),
('Hospital J','2000000010','Address H10'),
('Hospital K','2000000011','Address H11'),
('Hospital L','2000000012','Address H12'),
('Hospital M','2000000013','Address H13'),
('Hospital N','2000000014','Address H14'),
('Hospital O','2000000015','Address H15'),
('Hospital P','2000000016','Address H16'),
('Hospital Q','2000000017','Address H17'),
('Hospital R','2000000018','Address H18'),
('Hospital S','2000000019','Address H19'),
('Hospital T','2000000020','Address H20');

-- Donors (20)
INSERT INTO Donors (Name, Age, BloodGroup, Contact, Address, LastDonationDate, HealthStatus)
VALUES
('Donor 1',25,'A+','3000001001','123 Main St','2023-01-10','Healthy'),
('Donor 2',30,'B+','3000001002','456 Elm St','2023-02-15','Healthy'),
('Donor 3',22,'O-','3000001003','789 Oak St','2023-03-20','Healthy'),
('Donor 4',35,'AB+','3000001004','321 Pine St','2023-04-25','Unhealthy'),
('Donor 5',28,'O+','3000001005','654 Maple St','2023-05-30','Healthy'),
('Donor 6',40,'A-','3000001006','987 Cedar St','2023-06-15','Healthy'),
('Donor 7',50,'B-','3000001007','111 Birch St','2023-07-10','Unhealthy'),
('Donor 8',33,'AB-','3000001008','222 Walnut St','2023-08-05','Healthy'),
('Donor 9',29,'A+','3000001009','333 Cherry St','2023-09-01','Healthy'),
('Donor 10',31,'B+','3000001010','444 Spruce St','2023-10-10','Healthy'),
('Donor 11',24,'O-','3000001011','555 Ash St','2023-11-15','Unhealthy'),
('Donor 12',27,'AB+','3000001012','666 Fir St','2023-12-20','Healthy'),
('Donor 13',45,'A-','3000001013','777 Redwood St','2024-01-25','Healthy'),
('Donor 14',38,'B-','3000001014','888 Poplar St','2024-02-28','Unhealthy'),
('Donor 15',26,'AB-','3000001015','999 Willow St','2024-03-05','Healthy'),
('Donor 16',32,'O+','3000001016','1010 Cedar St','2024-04-10','Healthy'),
('Donor 17',36,'A+','3000001017','1111 Pine St','2024-05-15','Healthy'),
('Donor 18',29,'B+','3000001018','1212 Elm St','2024-06-20','Healthy'),
('Donor 19',41,'O-','3000001019','1313 Oak St','2024-07-25','Unhealthy'),
('Donor 20',34,'AB+','3000001020','1414 Maple St','2024-08-30','Healthy');

-- Patients (20)
INSERT INTO Patients (Name, Age, BloodGroup, HospitalID, Condition)
VALUES
('Patient 1',45,'A+',1,'Condition A'),
('Patient 2',50,'B+',2,'Condition B'),
('Patient 3',30,'O-',3,'Condition C'),
('Patient 4',35,'AB+',4,'Condition D'),
('Patient 5',40,'O+',5,'Condition E'),
('Patient 6',55,'A-',6,'Condition F'),
('Patient 7',60,'B-',7,'Condition G'),
('Patient 8',42,'AB-',8,'Condition H'),
('Patient 9',38,'A+',9,'Condition I'),
('Patient 10',47,'B+',10,'Condition J'),
('Patient 11',52,'O-',11,'Condition K'),
('Patient 12',33,'AB+',12,'Condition L'),
('Patient 13',29,'O+',13,'Condition M'),
('Patient 14',36,'A-',14,'Condition N'),
('Patient 15',44,'B-',15,'Condition O'),
('Patient 16',39,'AB-',16,'Condition P'),
('Patient 17',41,'A+',17,'Condition Q'),
('Patient 18',37,'B+',18,'Condition R'),
('Patient 19',48,'O-',19,'Condition S'),
('Patient 20',46,'AB+',20,'Condition T');

-- BloodStock (20)
INSERT INTO BloodStock (BloodGroup, UnitsAvailable, ExpiryDate, CollectedDate, Status)
VALUES
('A+',10,'2024-12-31','2023-01-01','Available'),
('B+',8,'2024-11-30','2023-02-01','Available'),
('O-',12,'2024-10-31','2023-03-01','Available'),
('AB+',5,'2024-09-30','2023-04-01','Available'),
('O+',15,'2024-08-31','2023-05-01','Available'),
('A-',7,'2024-07-31','2023-06-01','Available'),
('B-',9,'2024-06-30','2023-07-01','Available'),
('AB-',6,'2024-05-31','2023-08-01','Available'),
('A+',11,'2024-04-30','2023-09-01','Available'),
('B+',10,'2024-03-31','2023-10-01','Available'),
('O-',14,'2024-02-29','2023-11-01','Available'),
('AB+',8,'2024-01-31','2023-12-01','Available'),
('O+',16,'2025-01-31','2024-01-01','Available'),
('A-',9,'2025-02-28','2024-02-01','Available'),
('B-',7,'2025-03-31','2024-03-01','Available'),
('AB-',6,'2025-04-30','2024-04-01','Available'),
('A+',10,'2025-05-31','2024-05-01','Available'),
('B+',8,'2025-06-30','2024-06-01','Available'),
('O-',12,'2025-07-31','2024-07-01','Available'),
('AB+',5,'2025-08-31','2024-08-01','Available');

-- Donations (20)
INSERT INTO Donations (DonorID, BloodGroup, DonationDate, UnitsDonated)
VALUES
(1,'A+','2023-01-15',1),(2,'B+','2023-02-16',2),(3,'O-','2023-03-17',1),
(4,'AB+','2023-04-18',2),(5,'O+','2023-05-19',1),(6,'A-','2023-06-20',2),
(7,'B-','2023-07-21',1),(8,'AB-','2023-08-22',2),(9,'A+','2023-09-23',1),
(10,'B+','2023-10-24',2),(11,'O-','2023-11-25',1),(12,'AB+','2023-12-26',2),
(13,'A-','2024-01-27',1),(14,'B-','2024-02-28',2),(15,'AB-','2024-03-29',1),
(16,'O+','2024-04-30',2),(17,'A+','2024-05-31',1),(18,'B+','2024-06-01',2),
(19,'O-','2024-07-02',1),(20,'AB+','2024-08-03',2);

-- DonorHistory (20)
INSERT INTO DonorHistory (DonorID, DonationDate, UnitsDonated, HealthCheckStatus)
VALUES
(1,'2022-12-01',1,'Good'),(2,'2022-12-02',2,'Average'),(3,'2022-12-03',1,'Good'),
(4,'2022-12-04',2,'Poor'),(5,'2022-12-05',1,'Good'),(6,'2022-12-06',2,'Average'),
(7,'2022-12-07',1,'Good'),(8,'2022-12-08',2,'Poor'),(9,'2022-12-09',1,'Good'),
(10,'2022-12-10',2,'Average'),(11,'2022-12-11',1,'Good'),(12,'2022-12-12',2,'Poor'),
(13,'2022-12-13',1,'Good'),(14,'2022-12-14',2,'Average'),(15,'2022-12-15',1,'Good'),
(16,'2022-12-16',2,'Poor'),(17,'2022-12-17',1,'Good'),(18,'2022-12-18',2,'Average'),
(19,'2022-12-19',1,'Good'),(20,'2022-12-20',2,'Poor');

-- BloodTests (20)
INSERT INTO BloodTests (DonorID, TestDate, Result, Remarks)
VALUES
(1,'2023-01-20','Pass','All good'),(2,'2023-01-21','Fail','Issue found'),
(3,'2023-01-22','Pass','All good'),(4,'2023-01-23','Fail','Issue found'),
(5,'2023-01-24','Pass','All good'),(6,'2023-01-25','Pass','All good'),
(7,'2023-01-26','Fail','Issue found'),(8,'2023-01-27','Pass','All good'),
(9,'2023-01-28','Fail','Issue found'),(10,'2023-01-29','Pass','All good'),
(11,'2023-01-30','Pass','All good'),(12,'2023-01-31','Fail','Issue found'),
(13,'2023-02-01','Pass','All good'),(14,'2023-02-02','Fail','Issue found'),
(15,'2023-02-03','Pass','All good'),(16,'2023-02-04','Pass','All good'),
(17,'2023-02-05','Fail','Issue found'),(18,'2023-02-06','Pass','All good'),
(19,'2023-02-07','Fail','Issue found'),(20,'2023-02-08','Pass','All good');

-- BloodCamps (20)
INSERT INTO BloodCamps (Location, Date, Organizer, TotalDonors)
VALUES
('Location 1','2023-03-01','Organizer 1',50),('Location 2','2023-03-02','Organizer 2',45),
('Location 3','2023-03-03','Organizer 3',55),('Location 4','2023-03-04','Organizer 4',60),
('Location 5','2023-03-05','Organizer 5',40),('Location 6','2023-03-06','Organizer 6',50),
('Location 7','2023-03-07','Organizer 7',65),('Location 8','2023-03-08','Organizer 8',70),
('Location 9','2023-03-09','Organizer 9',55),('Location 10','2023-03-10','Organizer 10',60),
('Location 11','2023-03-11','Organizer 11',50),('Location 12','2023-03-12','Organizer 12',45),
('Location 13','2023-03-13','Organizer 13',55),('Location 14','2023-03-14','Organizer 14',60),
('Location 15','2023-03-15','Organizer 15',40),('Location 16','2023-03-16','Organizer 16',50),
('Location 17','2023-03-17','Organizer 17',65),('Location 18','2023-03-18','Organizer 18',70),
('Location 19','2023-03-19','Organizer 19',55),('Location 20','2023-03-20','Organizer 20',60);

-- Appointments (20)
INSERT INTO Appointments (DonorID, HospitalID, ScheduledDate, Status)
VALUES
(1,1,'2023-04-01','Scheduled'),(2,2,'2023-04-02','Completed'),(3,3,'2023-04-03','Scheduled'),
(4,4,'2023-04-04','Cancelled'),(5,5,'2023-04-05','Scheduled'),(6,6,'2023-04-06','Completed'),
(7,7,'2023-04-07','Scheduled'),(8,8,'2023-04-08','Cancelled'),(9,9,'2023-04-09','Scheduled'),
(10,10,'2023-04-10','Completed'),(11,11,'2023-04-11','Scheduled'),(12,12,'2023-04-12','Cancelled'),
(13,13,'2023-04-13','Scheduled'),(14,14,'2023-04-14','Completed'),(15,15,'2023-04-15','Scheduled'),
(16,16,'2023-04-16','Cancelled'),(17,17,'2023-04-17','Scheduled'),(18,18,'2023-04-18','Completed'),
(19,19,'2023-04-19','Scheduled'),(20,20,'2023-04-20','Cancelled');

-- EmergencyRequests (20)
INSERT INTO EmergencyRequests (HospitalID, BloodGroup, UnitsRequired, UrgencyLevel)
VALUES
(1,'A+',3,'High'),(2,'B+',2,'Medium'),(3,'O-',4,'High'),(4,'AB+',1,'Low'),
(5,'O+',5,'High'),(6,'A-',3,'Medium'),(7,'B-',2,'Low'),(8,'AB-',4,'High'),
(9,'A+',3,'Medium'),(10,'B+',2,'Low'),(11,'O-',4,'High'),(12,'AB+',1,'Medium'),
(13,'O+',5,'High'),(14,'A-',3,'Low'),(15,'B-',2,'Medium'),(16,'AB-',4,'High'),
(17,'A+',3,'Low'),(18,'B+',2,'Medium'),(19,'O-',4,'High'),(20,'AB+',1,'Low');

-- Requests (20)
INSERT INTO Requests (HospitalID, BloodGroup, UnitsRequired, RequestDate, Status)
VALUES
(1,'A+',2,'2023-01-05','Pending'),(2,'B+',3,'2023-01-06','Completed'),(3,'O-',1,'2023-01-07','Pending'),
(4,'AB+',2,'2023-01-08','Completed'),(5,'O+',4,'2023-01-09','Pending'),(6,'A-',2,'2023-01-10','Completed'),
(7,'B-',3,'2023-01-11','Pending'),(8,'AB-',1,'2023-01-12','Completed'),(9,'A+',2,'2023-01-13','Pending'),
(10,'B+',3,'2023-01-14','Completed'),(11,'O-',1,'2023-01-15','Pending'),(12,'AB+',2,'2023-01-16','Completed'),
(13,'O+',4,'2023-01-17','Pending'),(14,'A-',2,'2023-01-18','Completed'),(15,'B-',3,'2023-01-19','Pending'),
(16,'AB-',1,'2023-01-20','Completed'),(17,'A+',2,'2023-01-21','Pending'),(18,'B+',3,'2023-01-22','Completed'),
(19,'O-',1,'2023-01-23','Pending'),(20,'AB+',2,'2023-01-24','Completed');

-- BloodTransfers (20)
-- Note: StockID, HospitalID, PatientID must exist. We used earlier sample inserts so these will match.
INSERT INTO BloodTransfers (StockID, HospitalID, PatientID, TransferDate, UnitsTransferred)
VALUES
(1,1,1,'2023-02-01',1),(2,2,2,'2023-02-02',2),(3,3,3,'2023-02-03',1),
(4,4,4,'2023-02-04',2),(5,5,5,'2023-02-05',1),(6,6,6,'2023-02-06',2),
(7,7,7,'2023-02-07',1),(8,8,8,'2023-02-08',2),(9,9,9,'2023-02-09',1),
(10,10,10,'2023-02-10',2),(11,11,11,'2023-02-11',1),(12,12,12,'2023-02-12',2),
(13,13,13,'2023-02-13',1),(14,14,14,'2023-02-14',2),(15,15,15,'2023-02-15',1),
(16,16,16,'2023-02-16',2),(17,17,17,'2023-02-17',1),(18,18,18,'2023-02-18',2),
(19,19,19,'2023-02-19',1),(20,20,20,'2023-02-20',2);

-- BloodCompatibility (8 common groups)
INSERT INTO BloodCompatibility (BloodGroup, CanDonateTo, CanReceiveFrom)
VALUES
('A+','A+, AB+','A+, A-, O+, O-'),
('A-','A+, A-, AB+, AB-','A-, O-'),
('B+','B+, AB+','B+, B-, O+, O-'),
('B-','B+, B-, AB+, AB-','B-, O-'),
('AB+','AB+','A+, A-, B+, B-, AB+, AB-, O+, O-'),
('AB-','AB+, AB-','AB-, A-, B-, O-'),
('O+','A+, B+, O+, AB+','O+, O-'),
('O-','Everyone','O-');

-- BloodExpiryAlerts (20) — references StockID (1..20 inserted above)
INSERT INTO BloodExpiryAlerts (StockID, ExpiryDate, NotificationSent)
VALUES
(1,'2024-12-31',0),(2,'2024-11-30',1),(3,'2024-10-31',0),(4,'2024-09-30',1),
(5,'2024-08-31',0),(6,'2024-07-31',1),(7,'2024-06-30',0),(8,'2024-05-31',1),
(9,'2024-04-30',0),(10,'2024-03-31',1),(11,'2024-02-29',0),(12,'2024-01-31',1),
(13,'2025-01-31',0),(14,'2025-02-28',1),(15,'2025-03-31',0),(16,'2025-04-30',1),
(17,'2025-05-31',0),(18,'2025-06-30',1),(19,'2025-07-31',0),(20,'2025-08-31',1);

-- BloodBankBranches (20)
INSERT INTO BloodBankBranches (Location, ManagerName, TotalStock)
VALUES
('Branch 1','Manager 1',500),('Branch 2','Manager 2',450),('Branch 3','Manager 3',550),
('Branch 4','Manager 4',600),('Branch 5','Manager 5',400),('Branch 6','Manager 6',500),
('Branch 7','Manager 7',650),('Branch 8','Manager 8',700),('Branch 9','Manager 9',550),
('Branch 10','Manager 10',600),('Branch 11','Manager 11',500),('Branch 12','Manager 12',450),
('Branch 13','Manager 13',550),('Branch 14','Manager 14',600),('Branch 15','Manager 15',400),
('Branch 16','Manager 16',500),('Branch 17','Manager 17',650),('Branch 18','Manager 18',700),
('Branch 19','Manager 19',550),('Branch 20','Manager 20',600);

-- Inventory (20)
INSERT INTO Inventory (ItemName, QuantityAvailable, LastUpdated)
VALUES
('Gloves',100,'2023-05-01'),('Masks',200,'2023-05-02'),('Syringes',150,'2023-05-03'),
('Bandages',300,'2023-05-04'),('IV Fluids',80,'2023-05-05'),('Scalpels',60,'2023-05-06'),
('Antiseptics',120,'2023-05-07'),('Gauze',250,'2023-05-08'),('Stethoscopes',40,'2023-05-09'),
('Thermometers',90,'2023-05-10'),('Defibrillators',10,'2023-05-11'),('Surgical Masks',180,'2023-05-12'),
('Sanitizers',220,'2023-05-13'),('Caps',130,'2023-05-14'),('Scrubs',110,'2023-05-15'),
('Aprons',70,'2023-05-16'),('Face Shields',85,'2023-05-17'),('Needles',160,'2023-05-18'),
('IV Stands',50,'2023-05-19'),('Wheelchairs',20,'2023-05-20');

-- Notifications (20) — uses UserID 1..20 created earlier
INSERT INTO Notifications (UserID, Message, DateSent)
VALUES
(1,'Your appointment is confirmed.','2023-06-01 10:00:00'),(2,'Donation reminder.','2023-06-02 11:00:00'),
(3,'New blood camp scheduled.','2023-06-03 12:00:00'),(4,'Test results available.','2023-06-04 13:00:00'),
(5,'Your feedback is appreciated.','2023-06-05 14:00:00'),(6,'Appointment rescheduled.','2023-06-06 15:00:00'),
(7,'Donation drive upcoming.','2023-06-07 16:00:00'),(8,'New hospital added.','2023-06-08 17:00:00'),
(9,'Urgent blood request.','2023-06-09 18:00:00'),(10,'Inventory update.','2023-06-10 19:00:00'),
(11,'Your appointment is confirmed.','2023-06-11 10:00:00'),(12,'Donation reminder.','2023-06-12 11:00:00'),
(13,'New blood camp scheduled.','2023-06-13 12:00:00'),(14,'Test results available.','2023-06-14 13:00:00'),
(15,'Your feedback is appreciated.','2023-06-15 14:00:00'),(16,'Appointment rescheduled.','2023-06-16 15:00:00'),
(17,'Donation drive upcoming.','2023-06-17 16:00:00'),(18,'New hospital added.','2023-06-18 17:00:00'),
(19,'Urgent blood request.','2023-06-19 18:00:00'),(20,'Inventory update.','2023-06-20 19:00:00');

-- Feedback (20)
INSERT INTO Feedback (UserID, Message, Rating)
VALUES
(1,'Great service!',5),(2,'Very helpful.',4),(3,'Satisfied.',4),(4,'Could be better.',3),
(5,'Excellent!',5),(6,'Not bad.',3),(7,'Good experience.',4),(8,'Average service.',3),
(9,'Will recommend.',5),(10,'Friendly staff.',4),(11,'Quick response.',5),(12,'Very professional.',5),
(13,'Helpful.',4),(14,'Could improve.',3),(15,'Fantastic!',5),(16,'Good job.',4),
(17,'Not satisfied.',2),(18,'Excellent service.',5),(19,'Average.',3),(20,'Very good.',4);

--------------------------
-- 4) Helpful example queries (8 per table group requested previously)
-- You can include these in README or use in the DB directly.
--------------------------

-- Example queries for BloodCompatibility
SELECT * FROM BloodCompatibility;
SELECT * FROM BloodCompatibility WHERE BloodGroup = 'O-';
SELECT BloodGroup, CanDonateTo FROM BloodCompatibility ORDER BY BloodGroup;
-- find groups that can donate to AB+
SELECT BloodGroup FROM BloodCompatibility WHERE CanDonateTo LIKE '%AB+%';
-- count compatibility rows
SELECT COUNT(*) AS CountCompatibility FROM BloodCompatibility;

-- Example queries for BloodExpiryAlerts
-- 1) All alerts
SELECT * FROM BloodExpiryAlerts;
-- 2) Alerts not yet sent
SELECT * FROM BloodExpiryAlerts WHERE NotificationSent = 0;
-- 3) Alerts ordered by expiry (soonest first)
SELECT * FROM BloodExpiryAlerts ORDER BY ExpiryDate ASC;
-- 4) Join to blood stock to see group and expiry
SELECT be.AlertID, bs.BloodGroup, be.ExpiryDate, be.NotificationSent
FROM BloodExpiryAlerts be
JOIN BloodStock bs ON be.StockID = bs.StockID
ORDER BY be.ExpiryDate;
-- 5) Count pending alerts
SELECT COUNT(*) AS PendingAlerts FROM BloodExpiryAlerts WHERE NotificationSent = 0;

-- Example query: top requesting hospital (EmergencyRequests)
SELECT TOP 1 HospitalID, SUM(UnitsRequired) AS TotalUnitsNeeded
FROM EmergencyRequests
GROUP BY HospitalID
ORDER BY TotalUnitsNeeded DESC;

-- Example: Stock low (UnitsAvailable < 5)
SELECT * FROM BloodStock WHERE UnitsAvailable < 5 ORDER BY UnitsAvailable ASC;

-- Example: Donors by blood group
SELECT BloodGroup, COUNT(*) AS NumDonors
FROM Donors
GROUP BY BloodGroup;

-- Add any more queries you want; include them in README for GitHub.

--------------------------
-- Done. End of script
--------------------------
