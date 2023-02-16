# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
</ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>
</details>

---

:pencil2:

SQLite was chosen as the database for this project. For this reason, we'll design it with the Entity-Relationship model in mind.
The database consists of 3 tables:  
Student: represents a student enrolled at the institution. It holds the columns student_id, first_name, last_name, date_of_birth and ssn. Student_id is the primary key of the table. Since it is a primary key, it will not store any null or duplicate values. Student_id would also be an auto-incremented field in the database. The student_id would also act as a foreign key in the Assessment table described below. The Social Security Number is held in Finnish format, and should be valid for the date_of_birth inserted.

Assessment: represents the grade that a student has achieved for a specific course. It holds the columns course_id, student_id, grade and date The grade of the student would be between the range 0 to 5. If the student would fail the course or be absent for the submissions to the extent of not meeting the evaluation criteria, they would be graded 0. For obvious reasons, the date has to be at most the day of the insertion. Furthermore, there can only be one pairing between a given student and a given course.

Course: represents a course offered by the institution, with all its identifying information. It holds the columns course_id, title, teacher, code and ects. Course_id is the primary key of the table, referenced in the Assessment table. The code of the course is expected to be a unique alphanumeric value, whereas the ects field would accept values greater than 0.

The database stores a collection of students, a collection of grades, and a collection of assessments linking students and courses. Each assessment represents the grade a student has achieved in the related course

![PWP DB Class Diagram drawio (1)](https://user-images.githubusercontent.com/64101118/218510523-e662fa3e-7032-450a-9f8f-7827d3478ee1.png)

<strong> Student table </strong>

|   **Name**    |  **Type**   |              **Restrictions**               |             **Description**              | **Characteristics** | **Links** |
|:-------------:|:-----------:|:-------------------------------------------:|:----------------------------------------:|:-------------------:|:---------:|
|  student_id   |   integer   |||           not null, autogenerated           |               primary key                | 
|  first_name   | varchar(64) |||                  not null                   || 
|   last_name   | varchar(64) |||                  not null                   ||
| date_of_birth |    date     |      it has to be before today's date       ||                 not null                 ||
|      ssn      | varchar(11) | has to be valid for the given date of birth | social security number in Finnish format |  not null, unique   ||

<strong> Assessment table </strong>

|  **Name**  | **Type** |   **Restrictions**    |          **Description**          | **Characteristics** | **Links** |
|:----------:|:--------:|:---------------------:|:---------------------------------:|:-------------------:|:---------:|
| course_id  | integer  |||       not null        | primary key, foreign key(Course)  | 
| student_id | integer  |||       not null        | primary key, foreign key(Student) | 
|   grade    | integer  |      0<=grade<=5      ||             not null              ||
|    date    |   date   | date is at most today | date in which the exam was taken  |      not null       ||

<strong> Course table </strong>

| **Name**  |   **Type**   |                **Restrictions**                 | **Description**  | **Characteristics** | **Links** |
|:---------:|:------------:|:-----------------------------------------------:|:----------------:|:-------------------:|:---------:|
| course_id |   integer    |||             not null, autogenerated             |   primary key    | 
|   title   | varchar(255) |||                    not null                     || 
|  teacher  | varchar(255) |||                    not null                     ||
|   code    | varchar(12)  || Code that contains information about the course | not null, unique ||
|   ects    |   integer    |                     ects>0                      ||     not null     ||



---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|             **Task**              |   **Student**    | **Estimated time** |
|:---------------------------------:|:----------------:|:------------------:|
|        Meeting and diagram        |       All        |        1.5h        | 
| Models implementation and testing |  Lorenzo Medici  |         2h         | 
|  Database Initialisation Script   |   Daniel Szabo   |         2h         | 
|           Documentation           | Alessandro Nardi |       45 min       | 
|           Documentation           | Pranav Bahulekar |       45 min       | 
|||| 