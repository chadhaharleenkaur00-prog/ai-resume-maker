# Database Design

## Database Choice

Database: PostgreSQL

Why PostgreSQL?

- Relational data fits the resume domain well.
- Strong support for relationships and constraints.
- Production-ready and widely used in industry.
- Works seamlessly with Prisma ORM.

----

## Entity Relationship Overview

User (1)                         Template(1)
   |                                 |
   |                                 |------< (many) Resume 
   |------< (many) Resume 
                    |(1)
      ---------------------------------------------------------
      |             |          |         |          |         |
 (many)Education  Experience   Project   Skill  Certification Achievement
                   |
                   |
              AiGeneration

----

## Tables

1. User

Stores information about registered users.

Column	    Type	 Constraints

id          UUID	 PK
name	    String	 NOT NULL
email	    String	 UNIQUE, NOT NULL
password	String	 NOT NULL
image	    String	 Nullable
createdAt	DateTime Default Now
updatedAt	DateTime Auto Updated

Relationships

- One User can have many Resumes.

----

2. Resume

Stores the main resume information.

Column	    Type	 Constraints

id	        UUID	 PK
title	    String	 NOT NULL
jobTitle	String	 Nullable
summary 	Text	 Nullable
templateId	UUID	 FK
userId	    UUID	 FK
createdAt	DateTime Default Now
updatedAt	DateTime Auto Updated

Relationships

- Belongs to one User.
- Has many Education entries.
- Has many Experience entries.
- Has many Projects.
- Has many Skills.
- Has many Certifications.
- Has many Achievements.
- Has many AI generations.

⸻

3. Education

Stores educational details.

Column	        Type

id	            UUID
institution	    String
degree	        String
fieldOfStudy	String
score	        Float
scoreType       String?
startDate	    Date
endDate	        Date
description	    Text
resumeId	    UUID (FK)
resume          Resume   @relation(fields: [resumeId], references: [id])


Relationships

- Belongs to one Resume.
- Can be more than 1 for every resume

⸻

4. Experience

Stores work experience.

Column  	Type

id	        UUID
company	    String
position	String
location	String
description	Text
startDate	Date
endDate	    Date
isCurrent	Boolean
resumeId	UUID (FK)

Relationships

- Belongs to one Resume.
- Can be more than 1 for every resume

⸻

5. Project

Stores projects displayed on the resume.

Column	    Type

id	        UUID
title	    String
description	Text
techStack	String
githubUrl	String
liveUrl	    String
resumeId	UUID (FK)

Relationships

- Belongs to one Resume.

⸻

6. Skill

Stores user skills.

Column	    Type

id	        UUID
category	String
name	    String
resumeId	UUID (FK)

Example

Frontend | React
Backend | ASP.NET Core
Database | PostgreSQL

Relationships

- Belongs to one Resume.

----

7. Certification

Stores certifications.

Column	    Type
id	        UUID
title	    String
issuer	    String
issueDate	Date
credentialUrl String
resumeId	UUID (FK)

Relationships

- Belongs to one Resume.

⸻

8. Achievement

Stores achievements and awards.

Column	Type
id	UUID
title	String
description	Text
resumeId	UUID (FK)

Relationships

- Belongs to one Resume.

⸻

9. Template

Stores available resume templates.

Column	    Type

id	        UUID
name	    String
thumbnail	String
createdAt	DateTime

Relationships

- One Template can be used by many Resumes.

⸻

10. AiGeneration

Stores AI-generated content history.

Column	    Type
id	        UUID
prompt	    Text
response	Text
type	    String
resumeId	UUID (FK)
createdAt	DateTime

Example Types

SUMMARY
PROJECT_DESCRIPTION
EXPERIENCE_BULLET
ATS_SUGGESTION

Relationships

- Belongs to one Resume.

⸻

## Relationship Summary

User
 └── Resume
      ├── Education
      ├── Experience
      ├── Project
      ├── Skill
      ├── Certification
      ├── Achievement
      └── AiGeneration
Template
 └── Resume

⸻

## Cardinality

User            1 ---- < Resume
Resume          1 ---- < Education
Resume          1 ---- < Experience
Resume          1 ---- < Project
Resume          1 ---- < Skill
Resume          1 ---- < Certification
Resume          1 ---- < Achievement
Resume          1 ---- < AiGeneration
Template        1 ---- < Resume

⸻

## Indexes

User

- email (unique)

Resume

- userId
- templateId

Education

- resumeId

Experience

- resumeId

Project

- resumeId

Skill

- resumeId

Certification

- resumeId

Achievement

- resumeId

AiGeneration

- resumeId

----

## Future Enhancements

- Resume sharing links
- Resume version history
- Team collaboration
- Resume analytics
- AI usage quotas
- Subscription plans
- Cover letter generation
- Job tracking system