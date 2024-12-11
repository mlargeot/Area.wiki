<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

# Backend Integration

## Table of Contents

- [Services](#services)
  - [Add a New Service](#add-a-new-service)
- [Actions](#actions)
  - [Create from an Existing Service](#create-from-an-existing-service)
  - [Create from Scratch](#create-from-scratch)
- [Reactions](#reactions)
  - [Create from an Existing Service](#create-from-an-existing-service-1)
  - [Create from Scratch](#create-from-scratch-1)

---

## Services

### Add a New Service

To add a new service, follow the steps in the [Actions](#actions) or [Reactions](#reactions) sections based on your requirement.

---

## Actions

### Create from an Existing Service

To create actions based on an existing service, refer to the same principles as described for reactions in the [Reactions](#reactions) section below.

### Create from Scratch

Refer to the instructions in the [Reactions](#reactions) section for guidance on creating a service from scratch, adjusting for action-specific details.

---

## Reactions

> **Note**: The term **service** in this context refers to external applications (e.g., GitHub, Spotify). Within the code, it refers to utility functions (e.g., `sendMessageToWebhook()`).

### Create from an Existing Service

To create a reaction based on an existing service, modify the following files:

- `backend/src/reactions/${SERVICE_NAME}/r_${SERVICE_NAME}.service.ts`
- `backend/src/reactions/reactions.service.ts`

#### **Creating Your Reaction Service**

Inside the `r_${SERVICE_NAME}.service.ts` file, you will find a class structured like this:

```typescript
@Injectable()
export class Reactions${SERVICE_NAME}Service {
}
```

Add a new service method within this class using the following pattern:

```typescript
async serviceName(params: {}) {
    const {} = params;
    return;
}
```

For example:

```typescript
async sendMessageToWebhook(params: { url: string; content: string }) {
    const { url, content } = params;
    return;
}
```

Implement your reaction logic inside this method.

#### **Adding the Reaction to the Reactions List**

Inside the `backend/src/reactions/reactions.service.ts` file:

1. Add your service to the reaction registry:

```typescript
private reactionServiceRegistry: Record<string, Function> = {
    reaction_name: this.className.serviceName.bind(this.className),
};
```

For example, using `sendMessageToWebhook` for the Discord service:

```typescript
private reactionServiceRegistry: Record<string, Function> = {
    send_webhook_message: this.discordServices.sendMessageToWebhook.bind(this.discordServices),
};
```

2. Implement your reaction inside the default reaction list:

```typescript
private defaultReactions: Array<{
    service: string;
    reactions: Array<ReactionsDto>;
}> = [
    {
        service: "discord",
        reactions: [
            {
                name: "send_webhook_message",
                description: "Send a message to the targeted Discord webhook.",
                argumentsNumber: 2,
                argumentsExample: [
                    {
                        name: "webhook_url",
                        description: "URL of the Discord webhook to send the message to.",
                        example: "https://discord/webhook/example",
                        required: true,
                    },
                    {
                        name: "message_content",
                        description: "Content of the message to send.",
                        example: "A new issue has been assigned.",
                        required: true,
                    },
                ],
            },
        ],
    },
];
```

### Create from Scratch

#### Creating Necessary Files

To create reactions for a new service, create a directory named after your service in `backend/src/reactions/`.

Add the following files:

- `backend/src/reactions/${SERVICE_NAME}/r_${SERVICE_NAME}.service.ts`
- `backend/src/reactions/${SERVICE_NAME}/r_${SERVICE_NAME}.module.ts`

Define the logic for your service in these files, following the patterns described above.

---

Previous page: [Backend & Database](https://github.com/mlargeot/Area/wiki/%5BAR3M-Spec%5D-Backend-&-Database)<br>
Next page: [Frontend](https://github.com/mlargeot/Area/wiki/Frontend)<br>