<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

# **Backend Integration**

## **Table of Contents**

- [Services](#services)
  - [Add a New Service](#add-a-new-service)
- [Actions](#actions)
  - [Create from Scratch](#create-from-scratch)
- [Reactions](#reactions)
  - [Create from Scratch](#create-from-scratch-1)

---

## **Services**

### **Adding a New Service**

If you want to integrate a new service, you'll typically need to create a provider that handles OAuth2 token retrieval (access and refresh tokens). These tokens will allow you to make authenticated API requests using the `Bearer token`.

---

#### **Step 1: Create an OAuth App**
Depending on how each service operates, you must create an **OAuth App** that will provide access and refresh tokens based on the selected scopes. Since each service has its own procedure, refer to its official documentation for guidance on creating an OAuth app.

After creating the app, retrieve the following credentials:
- `ClientId`
- `ClientSecret`

Add these credentials to the following environment files:  
- `env/back.env`  
- `backend/.env`  

Use the format below:  
```env
SERVICENAME_CLIENT_ID=your_client_id
SERVICENAME_CLIENT_SECRET=your_client_secret
```

---

#### **Step 2: Create the Provider File**
1. Navigate to the directory:  
   `backend/src/auth/services`.  
2. Create a new file named:  
   `{service}-provider.service.ts`.  
3. Define a class for the provider with your service-specific configuration.

---

#### **Example:**
```typescript
import { HttpException, HttpStatus, Injectable } from '@nestjs/common';
import { ProviderService, ProviderConfig } from './interfaces/provider.interface';
import { ProviderDto } from '../dto/provider-dto';
import axios from 'axios';
import * as qs from 'qs';

@Injectable()
export class ServicenameService implements ProviderService {
  config: ProviderConfig = {
    clientId: process.env.SERVICENAME_CLIENT_ID,
    clientSecret: process.env.SERVICENAME_CLIENT_SECRET,
    authorizationEndpoint: 'link_to_authorization_endpoint',
    scopes: ['scopesneeded'], // Replace with your required scopes
  };
}
```
This template demonstrates how to define the basic structure of a provider class. Modify the `authorizationEndpoint` and `scopes` according to your service's requirements. Ensure your implementation aligns with the service's API documentation.

---

#### **Step 3: Create exchange token method**
1. Create following prototype of the function:
```typescript
async exchangeCode(code: string): Promise<ProviderDto> {}
```

2. Implement retreive token.  
Each service as a different way to retreive token (POST/GET requests, ...). Refers to their official documentation.

3. Retreive and return informations.  
You have to collect infomations from the token and return them with the following format.
```typescript
return {
    provider: 'servicename',
    email: 'mail',
    accessToken: 'access_token',
    refreshToken: 'refresh_token',
    accountId: 'userid',
};
```

---

#### **Step 4: Register your service**
1. Got to `backend/src/auth/auth.modules.ts`  
2. Import your newly created service:
```typescript
import { ServicenameService } from './services/servicename-provider.service';
```
3. Add it to providers:
```typescript
providers: [ServicenameService]
```

---

## **Actions**

### **Create from Scratch**

> **Note**: if you want to create an action from an existing service, only the steps marked with ♻️ need to be followed.

#### **Step 1: Create the Action File**

1. Navigate to the directory:  
   `backend/src/automation/services`.
2. Create a file named:  
   `{service}.action.service.ts`.
3. Define a class for your actions in the file.

**Example**:

```typescript
import { Injectable } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';

@Injectable()
export class ActionsGithubService {
    constructor(private readonly httpService: HttpService) {}
}
```

---

#### **Step 2: Import the Service File**

1. Open the file:  
   `backend/src/automation/automation.module.ts`.
2. Import your action class and add it to the `providers` list.

**Example**:

```typescript
// Import your action class
import { ActionsGithubService } from 'src/automation/services/github.action.service';

@Module({
    providers: [
        // Add your action class to the providers list
        ActionsGithubService,
    ],
    controllers: [],
    imports: [],
    exports: []
})
export class AutomationModule {}
```

---

#### ♻️ **Step 3: Create the Action**

An action must include the following components:

- **Initialization Service** (_init service_).
- **Trigger Method** (_trigger method_):  
  - Via **Webhook**, or  
  - Via **Cron**.
- (Optional) **Destruction Service** (_destroy service_).

---

##### ♻️ **Step 3.1: Create the Initialization Service**

The initialization service validates action parameters and ensures the action can be set up.

Add the initialization logic in `{service}.action.service.ts`:

**Example**:

```typescript
@Injectable()
export class ActionsGithubService {
    constructor(private readonly httpService: HttpService) {}

    async initActionName(userId: string, params: {}) {
        // Initialization logic (e.g., API call, setup webhook)
        return { metadata_example: "Action setup successfully" };
    }
}
```

---

##### ♻️ **Step 3.2: Create the Triggering Service**

###### **Triggering via Webhook**

1. Add an API route in:  
   `backend/src/webhooks/webhook.controller.ts`.

**Example**:

```typescript
@Controller('webhook')
export class WebhookController {
    constructor(private readonly webhookService: WebhookService) {}

    @Post('github/example')
    async triggerGitExample(@Req() req) {
        return this.webhookService.yourWebhookService(req.body);
    }
}
```

2. Implement the webhook logic in:  
   `backend/src/webhooks/webhook.service.ts`.

**Example**:

```typescript
@Injectable()
export class WebhookService {
    async yourWebhookService(body: any): Promise<boolean> {
        // Webhook processing logic
        return true;
    }
}
```

###### **Triggering via Cron**

Add the `@Cron()` decorator in `{service}.action.service.ts`:

**Example**:

```typescript
import { Cron, CronExpression } from '@nestjs/schedule';

@Injectable()
export class ActionsGithubService {
    @Cron(CronExpression.EVERY_MINUTE)
    async regularCheckService() {
        // Periodic check logic
    }
}
```

---

#### ♻️ **Step 4: Add the Action to the Registry**

1. Open:  
   `backend/src/automation/services/default.action.service.ts`.
2. Import your action class.

**Example**:

```typescript
import { ActionsGithubService } from './github.action.service';

@Injectable()
export class ActionsService {
    constructor(private readonly githubService: ActionsGithubService) {}
}
```

3. Register the action in `actionServiceRegistry`.

**Example**:

```typescript
private actionServiceRegistry: Record<string, Function> = {
    action_name: this.githubService.initActionName.bind(this.githubService),
};
```

4. Add details to `defaultActions`.

**Example**:

```typescript
private defaultActions: Array<{ service: string; actions: Array<ActionsDto> }> = [
    {
        service: "Github",
        actions: [
            {
                name: "action_name",
                description: "Description of the action.",
                argumentsNumber: 1,
                argumentsExample: [
                    {
                        name: "argument",
                        description: "Description of the argument.",
                        example: "Example value",
                        type: "string",
                        required: true,
                    },
                ],
            },
        ],
    },
];
```

---

## **Reactions**

### **Create from Scratch**

> **Note**: if you want to create a reaction from an existing service, only the steps marked with ♻️ need to be followed.

#### **Step 1: Create the Reaction File**

1. Navigate to:  
   `backend/src/automation/services`.
2. Create a file:  
   `{service}.reaction.service.ts`.
3. Define a class for the reaction.

**Example**:

```typescript
@Injectable()
export class ReactionsGithubService {
    constructor(private readonly httpService: HttpService) {}
}
```

---

#### **Step 2: Import the Service File**

1. Open:  
   `backend/src/automation/automation.module.ts`.
2. Add the reaction class to the `providers` list.

**Example**:

```typescript
import { ReactionsGithubService } from 'src/automation/services/github.reaction.service';

@Module({
    providers: [ReactionsGithubService],
    controllers: [],
    imports: [],
    exports: []
})
export class AutomationModule {}
```

---

#### ♻️ **Step 3: Add the Reaction Logic**

Add the reaction method in `{service}.reaction.service.ts`:

**Example**:

```typescript
@Injectable()
export class ReactionsGithubService {
    async reactionName(userId: string, params: {}) {
        // Reaction logic
    }
}
```

---

#### ♻️ **Step 4: Register the Reaction**

1. Open:  
   `backend/src/automation/services/default.reaction.service.ts`.
2. Import the reaction class.

**Example**:

```typescript
import { ReactionsGithubService } from './github.reaction.service';

@Injectable()
export class ReactionsService {
    constructor(private readonly githubService: ReactionsGithubService) {}
}
```

3. Add the reaction to the `reactionServiceRegistry`.

**Example**:

```typescript
private reactionServiceRegistry: Record<string, Function> = {
    reaction_name: this.githubService.reactionName.bind(this.githubService),
};
```

4. Add details to `defaultReactions`.

**Example**:

```typescript
private defaultReactions: Array<{ service: string; reactions: Array<ReactionsDto> }> = [
    {
        service: "Github",
        reactions: [
            {
                name: "reaction_name",
                description: "Description of the reaction.",
                argumentsNumber: 1,
                argumentsExample: [
                    {
                        name: "argument",
                        description: "Description of the argument.",
                        example: "Example value",
                        type: "string",
                        required: true,
                    },
                ],
            },
        ],
    },
];
```

---

Previous page: [Backend & Database](https://github.com/mlargeot/Area/wiki/%5BAR3M-Spec%5D-Backend-&-Database)<br>
Next page: [Frontend](https://github.com/mlargeot/Area/wiki/Frontend)