<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

# Backend integration
## Table of content

- [Services](#services)
    - [Add new service](#add-new-service)
- [Actions](#actions)
    - [Create from existing service](#create-from-existing-service-1)
    - [Create from scratch](#create-from-scratch-1)
- [Reactions](#reactions)
    - [Create from existing service](#create-from-existing-service-2)
    - [Create from scratch](#create-from-scratch-2)

## Services
### Add new service

## Actions
### Create from existing service
### Create from scratch

## Reactions

> **Note**: The term **service** used in the titles refers to the services (applications) involved in the reactions (e.g., GitHub, Spotify). In the context of the code, however, the term *service* refers to a set of utility functions (e.g., `sendMessageToWebhook()`).

### Create from existing service

To create a reaction based on existing **service** you'll need to modify two files:

- `backend/src/reactions/${SERVICE_NAME}/r_${SERVICE_NAME}.service.ts`
- `backend/src/reactions/reactions.service.ts`

####

### Create from scratch

#### Creating necessary files
To create reactions on a new **service**, you'll need to create a directory with your service name inside the following one: `backend/src/reactions/`.

Once done, create the following files inside your directory:

- `backend/src/reactions/${SERVICE_NAME}/r_${SERVICE_NAME}.service.ts`
- `backend/src/reactions/${SERVICE_NAME}/r_${SERVICE_NAME}.module.ts`

---
Previous page: <br>
Next page: <br>
