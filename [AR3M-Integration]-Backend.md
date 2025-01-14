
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

### Create a Reaction from Scratch

> **Note:** If you want to add a reaction from an existing service, only the steps marked with ♻️ need to be followed.

#### Step 1: Create the Reaction File

> **Note**: If necessary, make sure to implement the required service and authentication before creating your reaction.

1. Navigate to `backend/src/automation/services`.
2. Create a file named `{service}.reaction.service.ts`.
3. In this file, define a class for your reactions.

**Example**:

```typescript
import { Injectable } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';

// Example: Using the GitHub service
@Injectable()
export class ReactionsGithubService {
    constructor(private readonly httpService: HttpService) {}
}
```

---

#### Step 2: Import the Service File

1. Open the `backend/src/automation/automation.module.ts` file.
2. Import your reaction class and add it to the `providers` list.

**Example**:

```typescript
// Import your reaction class
import { ReactionsGithubService } from 'src/automation/services/github.reaction.service';

@Module({
    providers: [
        // Add your reaction class to the providers list
        ReactionsGithubService,
    ],
    controllers: [],
    imports: [],
    exports: []
})
export class AutomationModule {}
```

---

#### ♻️ Step 3: Create the Reaction

In the `{service}.reaction.service.ts` file, add your reaction method using the following format:

```typescript
@Injectable()
export class ReactionsGithubService {
    constructor(private readonly httpService: HttpService) {}

    async reactionName(userId: string, params: {}) {
        // Implementation of the reaction
    }
}
```

##### Guidelines:

- The reaction **must** be asynchronous.
- The reaction **must** accept two parameters:
    - `userId`: Useful for retrieving authorization tokens or user data from the database.
    - `params`: A JSON object containing the parameters required to execute the reaction (e.g., `params: { url: string, content: string }`).

> **Note**: Follow the provided format for the reaction method arguments.

---

#### Step 4: Add the Reaction to the Registry

1. Open the `backend/src/automation/services/default.reaction.service.ts` file.
2. Perform the following steps:

##### 1. Import the Reaction Class

**Example**:

```typescript
// Import your reaction service class
import { ReactionsGithubService } from './github.reaction.service';

@Injectable()
export class ReactionsService {
    constructor(
        // Add your class to the constructor
        private readonly githubService: ReactionsGithubService
    ) {}
}
```

##### ♻️ 2. Add the Reaction to the Registry

Add your reaction to the `reactionServiceRegistry` to enable execution based on the reaction name.

**Example**:

```typescript
private reactionServiceRegistry: Record<string, Function> = {
    // Add your reaction to the available reactions list
    reaction_name: this.githubService.reactionName.bind(this.githubService)
};
```

##### ♻️ 3. Add Reaction Details to the Default List

Include the details of your reaction in the `defaultReactions` array.

###### Data Format:

```typescript
// List of reactions
private defaultReactions: Array<{
    service: string;
    reactions: Array<ReactionsDto>;
}> = [];

// Reaction details
export class ReactionsDto {
    name: string;
    description: string;
    argumentsNumber: number;
    argumentsExample: ReactionArgumentDto[];
}

// Arguments
export class ReactionArgumentDto {
    name: string;
    description: string;
    example: string;
    type: string;
    required: boolean;
}
```

###### Example:

```typescript
private defaultReactions: Array<{
    service: string;
    reactions: Array<ReactionsDto>;
}> = [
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
                        example: "Example value for the argument",
                        type: "string",
                        required: true
                    }
                ]
            }
        ]
    }
];
```

---

Previous page: [Backend & Database](https://github.com/mlargeot/Area/wiki/%5BAR3M-Spec%5D-Backend-&-Database)  
Next page: [Frontend](https://github.com/mlargeot/Area/wiki/Frontend)
