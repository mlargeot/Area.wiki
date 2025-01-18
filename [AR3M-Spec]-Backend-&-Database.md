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

Service | Usage
-- | --
<img src="https://github.com/user-attachments/assets/1a607ff1-d938-4463-a80b-a23422923b67" width="50"> | Access information about repository events (Pull requests, issues, assignments, branches, etc.).
<img src="https://github.com/user-attachments/assets/93976c39-1373-456e-88c5-ff8a35d5a0f8" width="50"> | Monitor Twitch events such as live streams, new followers, or subscriptions.


### Schedule

Service | Usage
-- | --
<img src="https://github.com/user-attachments/assets/52c9de3c-6640-4b3f-b5cd-00b8f6164708" width="50"> | Schedule tasks based on Spotify events such as new releases or playlists updates.
<img src="https://github.com/user-attachments/assets/2b81fbb9-021f-4e0a-af49-67eec2237c91" width="50"> | Automate actions based on League of Legends in-game events or statistics.
<img src="https://www.iconpacks.net/icons/2/free-youtube-logo-icon-2431-thumb.png" width="50"> | Trigger scheduled tasks for YouTube events like new uploads or channel analytics.
<img src="https://github.com/user-attachments/assets/92ccebc9-c894-4350-bd7d-cb9e67cbe906" width="50"> | Automate workflows with Outlook calendar events, emails, or tasks.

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
Next page: [Backend integration](https://github.com/mlargeot/Area/wiki/%5BAR3M-Integration%5D-Backend)<br>
