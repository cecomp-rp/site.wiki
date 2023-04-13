### | User
>- name: String
>- nick: String
>- email: String //Required
>- access_level: Number
>- googleId: String
>- profilePic: String
>- tokens: [
>- - token: String //Required
>- - machine: String
>- - os: String
>- - ip: String
>- ]

### | News
>- title: String //Required
>- subtitle: String 
>- content: String //Required
>- author_id: String //Required

### | ContactForm
>- subject: String //Required
>- content: String //Required
>- form_class: String //Required
>- user_id: String
>- seen: Boolean

### | Poll
>- title: String //Required
>- content: String //Required
>- start_date: Date //Required
>- end_date: Date //Required
>- options: [
>- - desc: String
>- - img: String
>- - votes: Number
>- ]

### | PollVote
>- user_id: String //Required
>- poll_id: String //Required

### | Certificate
>- user_email: String //Required
>- content: String //Required

### | Transparency
>- title: String //Required
>- desc: String
>- value: Decimal128 
>- date: Date

---
Notes:
>- All of them have "created_at" and "updated_at" fields, by default.
>- **Images** encoded in base64.
>- **Dates** in UNIX format.