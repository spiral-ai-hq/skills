---
name: lms-courses
description: Works with Canvas, Moodle and Google Classroom to read and create assignments, attach rubrics, enter and export grades and feedback, and build or reorganize course content, through each platform's web UI, gradebook CSV import and export, or its API (Canvas REST API, Moodle web services, Google Classroom API). Use when a user asks to set up assignments in Canvas, Moodle or Google Classroom, bulk upload grades, export a gradebook, add a rubric, copy course content between terms, or pull submissions for grading.
---

# LMS Courses

Get course content, assignments and grades into and out of the learning management system correctly.

## When to use
- Building or restructuring a course: modules, pages, assignments, due dates.
- Grades and feedback: bulk entry, export, reconciliation with a rubric sheet.
- Students checking their own assignments and due dates.

## When not to use
- Changing institution-wide settings, roles or integrations. That is the LMS admin's job.
- Doing graded work for a student to submit as their own. Help them learn and plan instead.

## Before you start
1. Which platform and which instance (school URL), and the user's role (teacher, TA, student).
2. Access: UI only, or API access. Canvas uses a user access token or a developer key; Moodle needs web services enabled by an admin and a token; Google Classroom needs a Google Cloud project with the Classroom API and OAuth scopes. Tokens go in environment variables, never in chat or files.
3. The course ID and the exact assignments or modules in scope.
4. Student records are protected (for example FERPA in the US, GDPR in the EU). Keep exports local, do not paste names or grades into third-party tools, and share only with people allowed to see them.

Check the current API reference before calling: "Canvas LMS REST API" (canvas.instructure.com/doc/api), Moodle "Web service API functions" for the site's version, and Google "Classroom API" reference.

## Workflow
1. Read first. List the course's assignments, groups and weights, and the gradebook columns, so writes match existing items.
2. Assignments: set name, instructions, points, due date with time zone, availability window, submission type, group category and rubric. Draft them as a table for the user to approve before creating.
3. Grades, safest path first:
   - Gradebook CSV: export the gradebook, fill the assignment column, keep the ID columns untouched, re-import, and review the preview before confirming. Canvas and Moodle both support this.
   - API, for repeatable or large jobs.
4. API examples (confirm paths and parameters in the docs):

```bash
# Canvas: list assignments, then grade one submission with a comment
curl -H "Authorization: Bearer $CANVAS_TOKEN" \
  "https://school.instructure.com/api/v1/courses/123/assignments?per_page=100"
curl -X PUT -H "Authorization: Bearer $CANVAS_TOKEN" \
  "https://school.instructure.com/api/v1/courses/123/assignments/456/submissions/789" \
  -d "submission[posted_grade]=87" -d "comment[text_comment]=Clear argument; cite sources."

# Moodle: course contents via web services
curl "https://moodle.school.edu/webservice/rest/server.php?wstoken=$MOODLE_TOKEN&wsfunction=core_course_get_contents&moodlewsrestformat=json&courseid=42"
```

   Canvas paginates with `Link` headers; follow `rel="next"`. For Moodle assignment grades, look up the assignment functions (`mod_assign_*`) available on that site. For Google Classroom, grades are set on `courses.courseWork.studentSubmissions` (`draftGrade`, `assignedGrade` with an update mask), then the submission is returned to the student. Classroom only lets an API project change coursework and grades that the same project created; plan for UI entry otherwise.
5. Rubrics: match rubric criteria and point totals to the assignment points. Attach in the UI unless the platform's API for rubrics is confirmed for the version.
6. Course copy: use the platform's course import or copy tool, then fix due dates (date shift option where offered), broken links and publish state.
7. Verify: re-read grades or items after writing, compare counts and a sample against the source sheet.

## Checks / Common mistakes
- Grades posted versus hidden: check the posting or release policy before students see them.
- Time zones on due dates follow the course or user setting; confirm.
- Muted or excused submissions, late penalties and missing policies can change displayed scores.
- Do not edit ID columns in CSV imports.
- Test on one student or a sandbox course before bulk writes.
- Never post grades or feedback with another student's information.

## Output
- Items created or updated with links or IDs.
- Grade upload summary: count written, skipped and errors, kept locally.
- Any steps the user must finish in the UI.
