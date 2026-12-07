PERSON 3 FILES - REGISTRATION, PAYMENT AND FEEDBACK
College Event Management System (DBMS mini project)

NOTE
----
The team's master file in the repo already contains the Person 3 section.
Person 1 merged it and tested the master on Oracle 23ai with no errors.
Expected row counts: 10 venues, 10 events, 20 registrations, 16 payments,
15 feedback. This folder holds Person 3's supporting files.

WHAT IS IN THIS FOLDER
----------------------
sql/person3_section.sql
    A copy of the Person 3 section: sample data (Registration 20 rows,
    Payment 16, Feedback 15), the stored procedure register_student, report
    queries R1-R6 and the test cases (commented out). The three tables
    themselves are created in Section C of the master script, so this file
    has no CREATE TABLE.

menu/   (9 files - keep them together in ONE folder)
    menu.sql plus s_*.sql screens. A text menu for registration, payment,
    feedback, student view and reports.

docs/Test_Case_Document_Registration_Module.docx
    14 test cases with inputs, expected and actual results, plus screenshots.

docs/Person3_Report_Section.docx
    Ready-made section for the final report (tables, procedure, reports,
    screens, testing, normalization, improvements) with screenshots.

screenshots/
    tests/    the 14 test runs
    reports/  reports R1 to R4
    menu/     the menu demo
    tables/   DESCRIBE of the three tables

HOW TO RUN THE MENU
-------------------
1. Load the database first (run the master script on an empty schema).
2. In SQL*Plus, log in and run:
       @"<full path>\menu\menu.sql"
   All nine menu files must be in the same folder.
3. Type a number and press Enter. At "Press Enter to return to the menu..."
   press Enter. Choose 0 to leave.
4. The menu saves its changes. Reload the master script afterwards to get
   back to the clean data.
5. Nesting is limited to 20 levels by SQL*Plus. After about 18 actions,
   leave and run menu.sql again.

TESTED ON
---------
Oracle Database 11g Express Edition 11.2.0.2.0, SQL*Plus, using the 11g
script. The team's master was tested on Oracle 23ai by Person 1.

FOR THE FINAL REPORT
--------------------
Use docs/Person3_Report_Section.docx and the screenshots folder.
Possible improvements to mention: UNIQUE (student_id, event_id) on Feedback,
locking for the last-seat case, and a graphical front end.
