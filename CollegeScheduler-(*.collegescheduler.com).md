Example host: `https://uh.collegescheduler.com`.

Authentication details not yet documented. Functionality testable with [@cougargrades/collegescheduler](https://github.com/cougargrades/collegescheduler).

<hr>

## `GET /api/terms`

### Response
```json
[
  {
    "studentCareers": [
      
    ],
    "id": "Summer 2019",
    "title": "Summer 2019",
    "code": "2080"
  },
  {
    "studentCareers": [
      {
        "code": "UGRD",
        "description": "Undergraduate"
      }
    ],
    "id": "Fall 2019",
    "title": "Fall 2019",
    "code": "2090"
  }
]
```

<hr>

## `GET /api/terms/:term/courses/`

### Request
`:term` can be the the `id` property of a term returned from `/api/terms`. Example: `Fall 2019`

### Response
```javascript
[
  {
    "id": "SCM|6A01",
    "subjectLong": "SCM (Supply Chain Mgmt)",
    "subjectShort": "SCM",
    "subjectId": "SCM",
    "number": "6A01",
    "topic": null,
    "displayTitle": "6A01 Production & Operations Mgt",
    "title": "Production & Operations Mgt",
    "titleLong": "SCM (Supply Chain Mgmt) 6A01 - Production & Operations Mgt",
    "description": null,
    "hasTopics": false,
    "corequisites": null,
    "prerequisites": null
  },
  {
    "id": "ARCH|6A20",
    "subjectLong": "ARCH (Architecture)",
    "subjectShort": "ARCH",
    "subjectId": "ARCH",
    "number": "6A20",
    "topic": null,
    "displayTitle": "6A20 Environmental Technology 1",
    "title": "Environmental Technology 1",
    "titleLong": "ARCH (Architecture) 6A20 - Environmental Technology 1",
    "description": null,
    "hasTopics": false,
    "corequisites": null,
    "prerequisites": null
  },
  //... (2000+ more results)
]
```

<hr>

## `GET /api/terms/:term/subjects/: subject/courses/:course`

### Request
lorem ipsum

### Response
```javascript
{
	"id": "COSC|2430",
	"subjectLong": "COSC (Computer Science)",
	"subjectShort": "COSC",
	"subjectId": "COSC",
	"number": "2430",
	"topic": null,
	"displayTitle": "2430 Programming and Data Structure",
	"title": "Programming and Data Structure",
	"titleLong": "COSC (Computer Science) 2430 - Programming and Data Structure",
	"description": "Prerequisite(s): COSC 1430 and credit for or concurrent enrollment in MATH 1432 . Introduction to fundamental data structures: arrays, lists, stacks, queues, hash tables, trees; sorting and searching; graph algorithms; design, analysis, and comparison of algorithms. Correctness verification techniques such as assertions and invariants. Review program specification, unit testing, and debugging.",
	"hasTopics": false,
	"corequisites": "",
	"prerequisites": ""
}
```

### Undocumented endpoints
- Get currently enrolled data
    - https://uh.collegescheduler.com/api/data/Fall%202019
- Scheduling UI ?
    - https://uh.collegescheduler.com/api/terms/Fall%202019/schedule-favorites/mine
- Scheduling UI ?
    - https://uh.collegescheduler.com/api/terms/Fall%202019/schedules/generate
- Available subjects for a term
    - https://uh.collegescheduler.com/api/terms/Fall%202019/subjects
- Available courses for a subject for a term
    - https://uh.collegescheduler.com/api/terms/Fall%202019/subjects/COSC/courses
- More detailed information about a particular course (extended description, etc)
    - https://uh.collegescheduler.com/api/terms/Fall%202019/subjects/COSC/courses/2430
    - https://uh.collegescheduler.com/api/terms/Fall%202019/subjects/MATH/courses/4377
- Enumerate different grouped curriculum (`Core-Communication`, `Core-Life & Physical Sciences`, `Core-Language, Philosophy & Culture`, etc)
    - https://uh.collegescheduler.com/api/terms/Fall%202019/sectionattributes
- List available subjects by section attribute by term
    - https://uh.collegescheduler.com/api/terms/Fall%202019/sectionattributevalues/20/subjects
    - https://uh.collegescheduler.com/api/terms/Fall%202019/sectionattributevalues/RECO/subjects
- List available courses by subject, by section attribute, by term
    - https://uh.collegescheduler.com/api/terms/Fall%202019/sectionattributevalues/RECO/subjects/MATH/courses
- Enumerate available instructors for a term
    - https://uh.collegescheduler.com/api/terms/Fall%202019/instructors
- List all courses taught by an instructor for a term
    - https://uh.collegescheduler.com/api/terms/Fall%202019/instructor/1683/courses