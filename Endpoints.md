# News

**Get all news:**
GET /api/news/ ?page=
>- input: none
>- output: Array of news [title, subtitle, content, author_nick, created_at, updated_at]
>- permissions: none

**Get news by id:**
GET /api/news/:id
>- input: none
>- output: News [title, subtitle, content, author_nick, created_at, updated_at]
>- permissions: none

**Create news:**
POST /api/news
>- input: News [title, subtitle, content]
>- output: none
>- permissions: 'admin'

**Update news by id:**
PATCH /api/news/:id
>- input: News [title, subtitle, content]
>- output: none
>- permissions: 'admin'

**Delete news by id:**
DELETE /api/news/:id
>- input: none
>- output: none
>- permissions: 'admin'

# Contact Form

**Get all contact forms**
GET /api/contact/ ?page= ?seen= 
>- input: none
>- output: Array of ContactForm [subject, content, form_class, user_email /if exists/, created_at, updated_at]
>- permissions: 'admin'

**Get contact form by id**
GET /api/contact/:id
>- input: none
>- output: ContactForm [subject, content, form_class, user_email /if exists/, created_at, updated_at]
>- permissions: 'admin'

**Create contact form**
POST /api/contact
>- input: ContactForm [subject, content, form_class]
>- output: none
>- permissions: none

**Delete contact form by id**
DELETE /api/contact/:id
>- input: none
>- output: none
>- permissions: 'admin'

> Note: content in forms will be different for each form_class.

# Polls

**Get all polls**
GET /api/polls/ ?page= ?active=
>- input: none
>- output: Array of Poll [title, content, start_date, end_date, created_at, updated_at]
>- permissions: 'bcc'

**Get poll by id**
GET /api/polls/:id
>- input: none
>- output: Poll [title, content, start_date, end_date, created_at, updated_at]
>- permissions: 'bcc'

**Create poll**
POST /api/polls
>- input: Poll [title, content, start_date, end_date, options]
>- output: none
>- permissions: 'admin'

**Update poll by id**
PATCH /api/polls/:id
>- input: Poll [title, content, start_date, end_date, options]
>- output: none
>- permissions: 'admin'

**Delete poll by id**
DELETE /api/polls/:id
>- input: none
>- output: none
>- permissions: 'admin'

**Vote in poll**
POST /api/polls/vote/:id
>- input: option_number
>- output: none
>- permissions: 'bcc'

**Unvote in poll**
DELETE /api/polls/vote/:id
>- input: none
>- output: none
>- permissions: 'bcc'

>- If polls date is over, you can't vote and "votes" for each option will be returned.

# Certificates

**Get certificates by id**
GET /api/certificates/id/:id
>- input: none
>- output: Certificate [content, certificate_id, created_at, updated_at]
>- permissions: 'default'

**Get certificates by user email**
GET /api/certificates/email/:email ?page=
>- input: none
>- output: Array of Certificate [content, certificate_id, created_at, updated_at]
>- permissions: ('default' if email is the same as the logged user) OR ('bcc' if email is the same as the logged user) OR 'admin'

**Create certificate**
POST /api/certificates
>- input: Certificate [user_email, content]
>- output: none
>- permissions: 'admin'

**Delete certificate by id**
DELETE /api/certificates/:id
>- input: none
>- output: none
>- permissions: 'admin'

# Transparency

**Get all transparency items**
GET /api/transparency/ ?page=
>- input: none
>- output: Array of Transparency [title, desc, value, created_at, updated_at, date, item_id]
>- permissions: 'bcc'

**Get transparency summary**
GET /api/transparency/summary
>- input: none
>- output: [cash_total...]
>- permissions: 'bcc'

**Create transparency item**
POST /api/transparency/
>- input: Transparency [title, desc, value, date]
>- output: none
>- permissions: 'admin'

**Delete transparency item**
DELETE /api/transparency/:id
>- input: none
>- output: none
>- permissions: 'admin'


# Auth

---
Notes:
>- Use **JSON**!!!
>- If json response has "error", it means that something went wrong.

>- Page is from 0 to n (each one has 10 items).

