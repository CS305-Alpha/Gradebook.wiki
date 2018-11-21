# Gradebook Task List

Team members shall place their name next to a task item that they are claiming. Members should only claim items that can reasonable expect to do within an appropriate time frame. Once an item is completed, a corresponding change should be pushed to the repo. Once several related changes are completed, a pull request should be opened to merge the changed into the default branch. Once that is merged, the checkbox next to the task item should be filled in.

_Completed Milestones can be found at the bottom of this page._

#### Necessary constraints not currently in schema - May need to implement in a later milestone due to time constraints

*	[ ] Major.Name should be unique case-insensitively
*	[x] Any uniqueness check on `SchoolIssuedID` should be case-insensitive
*	[ ] Any uniqueness check on `Section.CRN` should be case-insensitive
*	[x] `SchoolIssuedID` should be unique among Student and Instructors
*	[x] `SchoolIssuedID` should not contain characters that are not allowed in SQL identifiers

## M7

Requirements that need Middleware
* 	3 
* 	[ ] Authentication - **Figueroa**
 * 	5.1 (Read) - **Middleton**
* 	[x] Expand existing /years endpoint to also return student years when called by a student, and all institutional years when no student/instructor id is provided. (Requires corresponding change to UI that can be assumed to have been made/manually provided during testing) 
 * 	5.2 (Read) - **DaSilva**
* 	[x] Expand existing /seasons endpoint to also return student season when called by a student, and all institutional seasons for the given year when no student/instructor id is provided. (Requires corresponding change to UI that can be assumed to have been made/manually provided during testing)
 * 	~11.6 (Read)~ - **Write only feature**
 * 	11.7.1 (Read) - **Figueroa**
* 	[ ] Add new /sectionreport endpoint that returns a filtered list of sections. Sections may be filtered in several manners: “mysections” (final name pending) returns sections that the user instructs/is enrolled in. Reports can also be filtered by term. In any case, the total number of sections retrieved may be optionally limited to reduce server/client load; an offset may be given to retrieve the next set of results.
 * 	11.7.2 (Read) - **Middleton**
*	[x] Add new /sectionschedule end point that returns an array of days that that the section will be held given a section id. Will use `significantDate` information to omit days where classes are not held (holidays, etc.)
 * 	15 (Write) - **DaSilva**
*	[x] Add new endpoint that takes in a .csv file containing a section roster to batch import student enrollment information and registers students for the section indicated in the call.

### New DB Functions needed

- [x] getTermSectionsReport - **Middleton**
- [x] getStudentSections - **Middleton**
- [x] getInstructorIDByIssuedID - **Figueroa**
- [x] getScheduleDates(sectionID)  _(new signature)_ - **Middleton**

### Other changes

- [x] Add 3 functions added to DB during M6 and an additional 3 during M7 and to Gradebook API - **Middleton**
- [x] Update `significantDate` schema (conceptual, logical, physical) - **Middleton**
- [ ] Update logical schema to note new constraints implemented via triggers - **Figueroa**
- [x] Update API for `getSignificantDates()` to match new schema of `SignficiantDate` table  - **Middleton**
- [x] Script to drop all defined functions - **DaSilva**

## M8

Requirements that need UI

At this point, tasks are being left in a general manner to allow for flexibility in how the design and implementation approach will proceed. More details to these tasks may be added during the two preceding milestones.

 * 	5.1 (Read)
*	[ ] Design
*	[ ] Implementation
 * 	5.1.3 (Read)
*	[ ] Design
*	[ ] Implementation
 * 	5.2 (Read)	
*	[ ] Design
*	[ ] Implementation
 * 	5.2.4 (Read)
*	[ ] Design
*	[ ] Implementation
 * 	11.6 (Read)
*	[ ] Design
*	[ ] Implementation
 * 	11.7.1 (Read)
*	[ ] Design
*	[ ] Implementation
 * 	11.7.2 (Read)
*	[ ] Design
*	[ ] Implementation
 * 	15 (Write)
*	[ ] Design
*	[ ] Implementation

## Completed Milestones

## M6
Add group roles to Gradebook
For development purposes, role names will have an alpha_ prefix. This prefix should be removed before release. These roles should be assigned to users when they are created (for example, inside the function addStudent().
* 	[x] alpha_GB_Student - **Middleton**
* 	[x] alpha_GB_Instructor - **Middleton**
* 	[x] alpha_GB_Registrar - **Middleton**
* 	[x] alpha_GB_RegistrarAdmin - **Middleton**
* 	[x] alpha_GB_Admissions - **Middleton**
* 	[x] alpha_GB_DBAdmin - **Middleton**

Update Access Controls on Tables - Finished (see branch `add-table-restrictions`and [PR #10](https://github.com/CS305-Alpha/Gradebook/pull/10))

Access for each table should be only through functions, though GB_DBAdmin and superusers can directly access and modify the tables. Ultimately, the tables would be owned by the gradebook role, though for development they will likely be set to be owned by the alpha role.

* 	[x] Course - **Figueroa**
* 	[x] Season - **Figueroa**
* 	[x] Term - **Figueroa**
* 	[x] SignificantDate - **Figueroa**
* 	[x] Instructor - **Figueroa**
* 	[x] Section - **Figueroa**
* 	[x] Grade - **Figueroa**
* 	[x] Section_GradeTier - **Figueroa**
* 	[x] Student - **Figueroa**
* 	[x] Major - **Figueroa**
* 	[x] Student_Major - **Figueroa**
* 	[x] Enrollee - **Figueroa**
* 	[x] AttendanceStatus - **Figueroa**
* 	[x] AttendanceRecord - **Figueroa**
* 	[x] Section_AssessmentComponent - **Figueroa**
* 	[x] Section_AssessmentItem - **Figueroa**
* 	[x] Enrollee_AssessmentItem - **Figueroa**

Update Access Controls on Existing DB Functions

addAttendanceMgmt.sql:
* 	[x] getScheduleDates(startDate DATE, endDate DATE, schedule VARCHAR(7)) Anyone - **DaSilva**
* 	[x] getAttendance(sectionID INT) GB_Instructor, GB_Registrar, GB_DBAdmin - **DaSilva**
* 	[x] getAttendance(year NUMERIC(4,0), seasonIdentification VARCHAR(20), course VARCHAR(8), sectionNumber VARCHAR(3) GB_Instructor, GB_Registrar, GB_DBAdmin - **DaSilva**

addInstructorMgmt.sql: All Gradebook users except for Students (they can access similar information through section information)

* 	[x] getInstructors() - **DaSilva**
* 	[x] getInstructor(Email Gradebook.Instructor.Email%TYPE) - **DaSilva**
* 	[x] getInstructor(instructorID INT) - **DaSilva**
* 	[x] getInstructorYears(instructorID INT) - **DaSilva**
* 	[x] getInstructorSeasons(instructorID INT, year NUMERIC(4,0)) - **DaSilva** 
* 	[x] getInstructorCourses(instructorID INT, year NUMERIC(4,0), seasonOrder NUMERIC(1,0)) - **DaSilva**
* 	[x] getInstructorSections(instructorID INT, year NUMERIC(4,0), seasonOrder NUMERIC(1,0)) - **DaSilva**
* 	[x] getInstructorSections(instructorID INT, instructorID INT, year NUMERIC(4,0), seasonOrder NUMERIC(1,0), courseNumber VARCHAR(8)) - **DaSilva**

addSeasonMgmt.sql: Anyone

* 	[x] getSeason(seasonIdentification VARCHAR(20)) - **Middleton**
* 	[x] getSeason(seasonOrder NUMERIC(1,0)) - **Middleton**
* 	[x] getSeasonOrder(seasonIdentification VARCHAR(20)) - **Middleton**

addSectionMgmt.sql: Anyone

* 	[x] getSectionID(year NUMERIC(4,0), seasonIdentification VARCHAR(20), course VARCHAR(8), sectionNumber VARCHAR(3)) - **Middleton**
* 	[x] getSectionID(year NUMERIC(4,0), seasonOrder NUMERIC(1,0), course VARCHAR(8), sectionNumber VARCHAR(3)) - **Middleton**
* 	[x] getSection(year NUMERIC(4,0), seasonIdentification VARCHAR(20), course VARCHAR(8), sectionNumber VARCHAR(3)) - **Middleton**
* 	[x] getSection(year NUMERIC(4,0), seasonOrder NUMERIC(1,0), course VARCHAR(8), sectionNumber VARCHAR(3)) - **Middleton**

Implement DB Functions (with unit tests where appropriate)

* 	[x] getStudentYears(studentID) - **Figueroa**
* 	[x] getYearsAsStudent() - **Figueroa**
* 	[x] getStudentSeasons(studentID, year) - **Figueroa**
* 	[x] getSeasonsAsStudent(year) - **Figueroa**
* 	[x] listSeasons() - **Figueroa**
* 	[x] addSignificantDate(term, date, name, closureStatus, reason) - **Figueroa**
* 	[x] getTermID(year, season) - **DaSilva**
* 	[x] getTermStart(termID) - **DaSilva**
* 	[x] getTermEnd(termID) - **DaSilva**
* 	[x] getSignificantDates(termID) - **DaSilva**
* 	[x] getTermCourseCount(termID) - **DaSilva**
* 	[x] getTermSectionCount(termID) - **DaSilva**
* 	[x] getTermInstructorCount(termID) - **DaSilva**
* 	[x] getTermStudentCount(termID) - **Middleton**
* 	[x] getTermSections(termID) - **Middleton**
* 	[x] getTermSectionsReport(termID) - **Figueroa**
* 	[x] addCourse(name, defaultTitle) - **DaSilva**
* 	[x] changeCourseDefaultTitle(courseName) - **DaSilva**
* 	[x] searchCourseTitle(title) - **DaSilva**
* 	[x] searchSectionTitles(termID, title) - **Middleton**
* 	[x] getCourseDefaultTitle(courseNumber) - **Middleton**
* 	[x] updateCourseName(number, title) - **Middleton**
* 	[x] showCoursesByYear(year) - **Middleton**
* 	[x] showCoursesByTerm(term) - **Middleton**
* 	[x] addStudent(fName, mName, lName, schoolIssuedID, email, year) - **Figueroa**
* 	[x] assignMajor(student, major) - **Figueroa**
* 	[x] revokeMajor(student, major) - **Figueroa**
* 	[x] searchStudent(fname, mName, lName) - **Middleton**
* 	[x] ~getStudentID(schoolIssuedID)~ _duplicate_
* 	[x] getMyStudentID() - **Middleton**
* 	[x] getStudentIDbyIssuedID(ID) - **Middleton**
* 	[x] getStudentIDbyEmail(email) - **Middleton**
* 	[x] getStudent(schoolIssuedID) - **Middleton**
* 	[x] assignMidtermGrade(student, midtermGradeAwarded) - **Middleton**
* 	[x] assignFinalGrade(student, midtermGradeAwarded) - **Middleton**
* 	[x] getSectionID(term, courseNumber, sectionNumber) - **Middleton**
* 	[x] getSectionID(term, CRN) - **Middleton**
* 	[x] getSection(sectionID) - **Middleton**

---
#### Functions added during M6 implementation (helper functions, and so forth):
*	[x] getInstructorName(instructorID) - **Middleton**
*	[x] isValidSQLID(VARCHAR) - **Figueroa**
*	[x] checkUniqueSchoolID(VARCHAR(50)) - **Figueroa**