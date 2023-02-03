## Backend
The following modules, classes were modified
### apps/backend/src/apikeys/
 - apikey.controller.ts
 - apikey.model.ts
 - apikey.service.ts
 - apikeys.module.ts

### apps/backend/src/apikeys/dto/
 - apikey.dto.ts
 - create-apikey.dto.ts

### apps/backend/src/authn/
 - apikey.strategy.ts
 - authn.service.ts

### apps/backend/src/evaluations/dto/
 - evaluation.dto.ts

### apps/backend/src/evaluations/
 - evaluation.model.ts
 - evaluations.controller.ts
 - evaluations.service.ts

### Class Diagram
![Groups_Api_Key_Class_Diagram-Backend drawio](https://user-images.githubusercontent.com/13986875/216518277-69ed1c12-c5d5-43ee-9cd3-2445ce251a16.png)

## Frontend
The following module was modified
### apps/frontend/src/components/global/groups/
 - GroupModal.vue

The following module was added
### apps/frontend/src/components/global/groups/
 - GroupAPIKeysModal.vue

### Class Diagram
![Groups_Api_Key_Class_Diagram-Frontend drawio](https://user-images.githubusercontent.com/13986875/216518412-b3e2b503-7c24-401d-8b24-634a37253bbc.png)

## Interfaces
The following interfaces were modified
- libs/interfaces/apikey/apikey.interface.ts
- libs/interfaces/apikey/create-apikey.interface.ts
- libs/interfaces/evaluation/evaluation.interface.ts

### Class Diagram
![Groups_Api_Key_Class_Diagram-Heimdall drawio](https://user-images.githubusercontent.com/13986875/216518608-763b8f54-1565-4ba5-a003-56429ccc3709.png)

## Database
The following database tables were modified
- ApiKeys (type and groupId)
- Evaluations (groupId)

### Class Diagram
![Groups_Api_Key_Class_Diagram-Database-backend drawio](https://user-images.githubusercontent.com/13986875/216518621-d6710ad9-bff1-4c2d-8f95-527d1db83d57.png)
