<details>
  <summary>Tenable.SC Connection Capability</summary>

## Additional Supporting `npm` package
Added the [adm-zip](https://github.com/cthackers/adm-zip) library used to decompress (in memory) the received zip file from the `/scanResults{id}/downloads` endpoint
### Installation
```
$ npm install adm-zip
```
### Frontend
The following modules, classes contain actions that direct impact the Tenable.SC Connection capability 

### apps/frontend/src/components/global/
  - UploadNexus.vue

The UploadNexus.vue is where the upload tabs are defined (Local Files, S3 Bucket, Splunk, Tenable, Samples)



</details>

<details>
  <summary>Group API Capability</summary>

## Backend
The following modules, classes were contain actions that direct impact the Group API capability 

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
![Groups_Api_Key_Class_Diagram-Backend drawio](https://user-images.githubusercontent.com/13986875/216655739-b55ee5c0-8b98-4109-a2a7-388f5cc2adbc.png)

## Frontend
The following module was modified implementing the Group API capability 
### apps/frontend/src/components/global/groups/
 - GroupModal.vue

The following module was added
### apps/frontend/src/components/global/groups/
 - GroupAPIKeysModal.vue

### Class Diagram
![Groups_Api_Key_Class_Diagram-Frontend drawio](https://user-images.githubusercontent.com/13986875/216643850-0a71b532-515b-4d17-a3bd-ea7274471463.png)

## Interfaces
The following interfaces were modified
- libs/interfaces/apikey/apikey.interface.ts
- libs/interfaces/apikey/create-apikey.interface.ts
- libs/interfaces/evaluation/evaluation.interface.ts

### Class Diagram
![Groups_Api_Key_Class_Diagram-Heimdall drawio](https://user-images.githubusercontent.com/13986875/216643270-9ad909fc-fb8b-403e-865b-656a134035b4.png)

## Database
The following database tables were modified
- ApiKeys (type and groupId)
- Evaluations (groupId)

### Class Diagram
![Groups_Api_Key_Class_Diagram-Database-backend drawio](https://user-images.githubusercontent.com/13986875/216644374-05816e40-b433-47fb-9bb8-3a71fee75790.png)
</details>

