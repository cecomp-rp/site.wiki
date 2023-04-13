#### | News

**Get all news:**
GET /api/news/ ?page=
>- input: none
>- output: Array of news [title, subtitle, content, author_nick, created_at, updated_at]
>- access level: none

**Get news by id:**
GET /api/news/:id
>- input: none
>- output: News [title, subtitle, content, author_nick, created_at, updated_at]
>- access level: none

**Create news:**
POST /api/news
>- input: News [title, subtitle, content]
>- output: none
>- access level: 10

**Update news by id:**
PATCH /api/news/:id
>- input: News [title, subtitle, content]
>- output: none
>- access level: 10

**Delete news by id:**
DELETE /api/news/:id
>- input: none
>- output: none
>- access level: 10

#### | Contact Form

**Get all contact forms**
GET /api/contact/ ?page= ?seen= 
>- input: none
>- output: Array of ContactForm [subject, content, form_class, user_email /if exists/, created_at, updated_at]
>- access level: 10

**Get contact form by id**
GET /api/contact/:id
>- input: none
>- output: ContactForm [subject, content, form_class, user_email /if exists/, created_at, updated_at]
>- access level: 10

**Create contact form**
POST /api/contact
>- input: ContactForm [subject, content, form_class]
>- output: none
>- access level: none

**Delete contact form by id**
DELETE /api/contact/:id
>- input: none
>- output: none
>- access level: 10

> Note: content in forms will be different for each form_class.

#### | Polls

**Get all polls**
GET /api/polls/ ?page= ?active=
>- input: none
>- output: Array of Poll [title, content, start_date, end_date, created_at, updated_at]
>- access level: 1

**Get poll by id**
GET /api/polls/:id
>- input: none
>- output: Poll [title, content, start_date, end_date, created_at, updated_at]
>- access level: 1

**Create poll**
POST /api/polls
>- input: Poll [title, content, start_date, end_date, options]
>- output: none
>- access level: 10

**Update poll by id**
PATCH /api/polls/:id
>- input: Poll [title, content, start_date, end_date, options]
>- output: none
>- access level: 10

**Delete poll by id**
DELETE /api/polls/:id
>- input: none
>- output: none
>- access level: 10

**Vote in poll**
POST /api/polls/vote/:id
>- input: option_number
>- output: none
>- access level: 1

**Unvote in poll**
DELETE /api/polls/vote/:id
>- input: none
>- output: none
>- access level: 1

>- If polls date is over, you can't vote and "votes" for each option will be returned.

#### | Certificates

**Get certificates by id**
GET /api/certificates/id/:id
>- input: none
>- output: Certificate [content, certificate_id, created_at, updated_at]
>- access level: 0

**Get certificates by user email**
GET /api/certificates/email/:email ?page=
>- input: none
>- output: Array of Certificate [content, certificate_id, created_at, updated_at]
>- access level: (0 & (1 if email is the same as the logged user)) OR 10

**Create certificate**
POST /api/certificates
>- input: Certificate [user_email, content]
>- output: none
>- access level: 10

**Delete certificate by id**
DELETE /api/certificates/:id
>- input: none
>- output: none
>- access level: 10

#### | Transparency

**Get all transparency items**
GET /api/transparency/ ?page=
>- input: none
>- output: Array of Transparency [title, desc, value, created_at, updated_at, date, item_id]
>- access level: 1

**Get transparency summary**
GET /api/transparency/summary
>- input: none
>- output: [cash_total...]
>- access level: 1

**Create transparency item**
POST /api/transparency/
>- input: Transparency [title, desc, value, date]
>- output: none
>- access level: 10

**Delete transparency item**
DELETE /api/transparency/:id
>- input: none
>- output: none
>- access level: 10


#### | Auth

---
Notes:
>- Use **JSON**!!!
>- If json response has "error", it means that something went wrong.

>- Page is from 0 to n (each one has 10 items).

