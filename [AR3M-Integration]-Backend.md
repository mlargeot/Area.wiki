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


## Services
### Add a New Service


## Actions
### Create from an Existing Service
### Create from Scratch


## Reactions

> **Note**: The term **service** in the titles refers to the services (applications) used in the reactions (e.g., GitHub, Spotify). In the code context, however, the term *service* refers to a set of utility functions (e.g., `sendMessageToWebhook()`).

### Create from an Existing Service

To create a reaction based on an existing **service**, you'll need to modify the following files:

- `backend/src/reactions/${SERVICE_NAME}/r_${SERVICE_NAME}.service.ts`
- `backend/src/reactions/reactions.service.ts`

#### **Creating Your Reaction *Service***

Inside the `r_${SERVICE_NAME}.service.ts` file, you will find a class with the following structure:

```typescript
// This example uses "discord" as the service name
@Injectable()
export class ReactionsDiscordService {
}
```

Add your new *service* method within this class using the following pattern:

```typescript
async serviceName(params: {}) {
    const {} = params;
    return;
}
```

For example, you can define parameters inside the `params` object like this:

```typescript
async sendMessageToWebhook(params: { url: string; content: string }) {
    const { url, content } = params;
    return;
}
```

You can then implement the logic for your reaction inside this method.

#### **Adding the Reaction to the Reactions List**

Now inside the `backend/src/reactions/reactions.service.ts` file, you'll need tom implement your *service* to the registry and add your reaction inside the default reaction list.

To add your *service* inside the registry, you need to add it to: 

```js
private reactionServiceRegistry: Record<string, Function> = {
}
```

with the following format: `reaction_name: this.className.serviceName.bind(this.className)`.

For example, with discord *services* list declared as `private readonly discordServices : ReactionsDiscordService` inside the `ReactionsService` class, and the *service* `sendMessageToWebhook`, you'll have something looking like this:

```js
private reactionServiceRegistry: Record<string, Function> = {
    send_webhook_message : this.discordServices.sendMessageToWebhook.bind(this.discordServices)
}
```

Finally, you need to implement your reaction inside the reaction list:

```js
 private defaultReactions: Array<{
    service: string;
    reactions: Array<ReactionsDto>;
  }> = []
```

Using the following dto's:
```js
export class ReactionArgumentDto {
  name: string;
  description: string;
  example: string;
  required: boolean;
}

export class ReactionsDto {
  name: string;
  description: string;
  argumentsNumber: number;
  argumentsExample: ReactionArgumentDto[];
}
```

Based on our `send_webhook_message` example, it should look to something like this:

```js
 private defaultReactions: Array<{
    service: string;
    reactions: Array<ReactionsDto>;
  }> =
[{
  service: "discord",
  reactions: [{
      name: "send_webhook_message",
      description: "Send message to the targeted discord webhook.",
      argumentsNumber: 2,
      argumentsExample: [{
          name: "webhook_url",
          description: "URL of the discord webhook to send message to.",
          example: "https://discord/webhook/dzkadlzakjdlzakjdlzakjdlzakjd",
          required: true
      },
      {
          name: "message_content",
          description: "Content of the message to send.",
          example: "A new Issue as been assigned.",
          required: true
      }],
  }],
}]
```

### Create from Scratch

#### Creating Necessary Files

To create reactions for a new **service**, you need to create a directory named after your service inside the following path: `backend/src/reactions/`.

Once the directory is created, add the following files:

- `backend/src/reactions/${SERVICE_NAME}/r_${SERVICE_NAME}.service.ts`
- `backend/src/reactions/${SERVICE_NAME}/r_${SERVICE_NAME}.module.ts`

Define the logic for your service in these files as described above.

---

**Previous page:**  
**Next page:** [Frontend](https://github.com/mlargeot/Area/wiki/Frontend)
