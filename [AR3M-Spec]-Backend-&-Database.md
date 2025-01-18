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

The backend of the AR3M project is built with **NestJS**, a progressive Node.js framework, providing scalability, modularity, and extensibility. It handles various responsibilities, including user management, OAuth integration, triggering mechanisms (webhooks and scheduled tasks), and dynamic action/reaction execution.

### Key Components of the Architecture

#### 1. **Modular Structure**

The backend is organized into distinct modules, each responsible for a specific functionality. This modular structure promotes separation of concerns, making the codebase easier to maintain, scale, and test.

**Example of Modules:**

- **Authentication (`auth`):** Handles user login, registration, and OAuth integration with services like GitHub, Spotify, and Twitch.
- **Automation (`automation`):** Core logic for actions, reactions, and managing triggers.
- **Webhooks (`webhooks`):** Processes incoming webhook payloads and executes corresponding reactions.
- **Applets (`applets`):** Manages user-defined combinations of actions and reactions.

---

#### 2. **Event Triggers**

The system supports two main types of triggers:

- **Webhooks:**  
    Events sent by external services (e.g., GitHub, Twitch) trigger actions and reactions. For instance:
    
    - A new pull request triggers a Discord notification.
    - A Twitch stream going live triggers a message in a designated Slack channel.
    
    Webhooks are managed through dedicated endpoints, implemented in the `webhooks` module. Incoming webhook payloads are processed and matched to the relevant applets stored in the database.
    
- **Scheduled Tasks:**  
    For services without webhook support, periodic checks are performed using scheduled tasks (e.g., Spotify playlist updates). These tasks use NestJS’s `@Cron` decorator, ensuring automated, time-based triggering of events.
    

---

#### 3. **Dynamic Action & Reaction Handling**

The **Automation Module** dynamically handles actions and reactions, enabling the addition of new services with minimal overhead.

**Workflow Overview:**

1. **Action Initialization:** Validates parameters and sets up triggers (e.g., webhook creation on GitHub).
2. **Reaction Execution:** Executes reactions based on user-configured applets (e.g., posting a comment on GitHub).
3. **Action Updates & Deletion:** Handles updates to actions and reactions dynamically, cleaning up triggers (e.g., deleting webhooks).

---

#### 4. **Database Integration**

The backend uses **MongoDB** for storing user data, applets, and metadata. Each user has their own set of applets, allowing flexibility in configuring unique actions and reactions.

**Database Responsibilities:**

- Storing **OAuth tokens** for authenticated API requests.
- Saving **applets** with metadata, ensuring proper linkage between actions and reactions.
- Tracking **trigger states** (e.g., Spotify playlist song count, issue states on GitHub).

---

#### 5. **Security and OAuth Integration**

- **OAuth 2.0 Support:** Provides secure authorization for external services like GitHub, Twitch, and Spotify. Tokens are securely stored and refreshed as needed.
- **Role-Based Access Control (RBAC):** Future implementations may support user roles for finer-grained permissions.

---

#### 6. **Scalability Features**

The architecture supports horizontal scalability with features like:

- Stateless REST API design for easy load balancing.
- Asynchronous task handling via NestJS’s dependency injection and service layers.
- Modular structure allows independent scaling of components (e.g., scaling the webhook module separately for high traffic).

---

### Folder Structure Example

Here’s how the backend is structured:

```plaintext
src/
|-- about/                  # Handles project information & metadata
|-- applets/                # Applet management (actions/reactions)
|-- auth/                   # Authentication & OAuth2 services
|-- automation/             # Core logic for actions, reactions, and triggering
|-- webhooks/               # Handles incoming webhook payloads
|-- schemas/                # Database schemas (User, Applet, etc.)
|-- utils/                  # Utility functions (e.g., logging)
|-- main.ts                 # Entry point of the application
```

---

### Example Request Flow

1. **Action Setup:**  
    A user configures an applet linking a GitHub event (e.g., new pull request) to a reaction (e.g., Discord notification).
    
2. **Trigger Event:**  
    When the GitHub webhook sends a payload, the `webhooks` module processes it, identifies the applet, and calls the `automation` module.
    
3. **Reaction Execution:**  
    The `automation` module executes the configured reaction via the relevant service module (e.g., `discord.reaction.service.ts`).
    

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
