<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

# Backend & Database
## Table of content
   - [Backend - Trigger of events](#backend---trigger-of-events)
   - [Backend - Architecture](#backend---architecture)
   - [Database - Architecture](#database---architecture)


---
## Backend - Trigger of events

In AR3M project, multiples ways are available to trigger events such as webhooks or schedule.

### Webhooks

| Service                          | Usage                                                                                          |
|----------------------------------|------------------------------------------------------------------------------------------------|
| <img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" width="50"> | Access information about repository events (Pull requests, issues, assignments, branches, etc.). |
| <img src="https://via.placeholder.com/50" width="50">       | [Coming soon]                                                                                 |


### Schedules

- [Coming soon]

---
## Backend - Architecture
---
## Database - Architecture

With the actual version of the app, the database is a single table with all users data inside. 

![image](https://github.com/user-attachments/assets/c11043e9-454f-4ac6-a635-1357a6b3648f)

- userId: Id of the user.
- username: Username of the user.
- email: Email of the user.
- password: Password of the user (encrypted)
- providers: List of object containing required access to services accessible via OAuth2
   - service
   - accessToken
   - refreshToken
   - accountId
- applets: List of the user's combinations of action/reaction.
   - appletId
   - userId
   - action
   - reaction

---
Previous page: [Accessibility](https://github.com/mlargeot/Area/wiki/%5BAR3M-Spec%5D-Accessibility)<br>
Next page: [Backend Integration](https://github.com/mlargeot/Area/wiki/%5BAR3M-Integration%5D-Backend)<br>
