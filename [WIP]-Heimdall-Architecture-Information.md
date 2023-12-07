<details>
 <summary><h2>Application Structure</h2></summary>
Heimdall is a Nest.js/Vue application that can be instantiated as a stand-alone, browser-only application called Heimdall-Lite or as a server based application called Heimdall Server or Heimdall with Backend.

Instructions listed here are not intended to teach the technologies being used by the application; they are simply intended to show how the main components are structured and located.

<details>
  <summary><h3>Heimdall-Lite</h3></summary>

It is a Typescript and Vue (lightweight JavaScript framework) application built on reactive web user interfaces that make up the front-end. It is a Single-Page-Application (SPA) containing 1 main shell page and multiple User Interface (UI) components that are loaded in response to user actions.

**Entry Point** – `app/frontend/main.ts ( new Vue({ … }).$mount(’#app’)`

**Supporting components:**
* router.js -> Defines the Vue Router, allows for application navigation from one page to another without reloading the pages. It also implements a listener for routing events globally across the application
* server.js -> Starts the Express server where the application will run, default port 8000 - used as an entrypoint for the npx deployment strategy.

### Frontend High Level Architecture
<p align="center">
  <img src=https://github.com/mitre/heimdall2/assets/13986875/48886cb8-7481-4900-a883-7a2c76fb024a />
</p>

### Components
* [Login](https://github.com/mitre/heimdall2/wiki/Heimdall-Frontend-Components#local-login)

</details>

<details>
  <summary><h3>Heimdall-Server</h3></summary>

It is a TypeScript and NestJs based, server-side application that leverages the Heimdall-Lite front-end and a Postgres DB.

**Entry Point** – `apps/backend/main.ts (async function bootstrap() { … }` uses the core function NestFactory to create a Nest application instance.

**Controller** - `apps/backend/app.controller.ts` contains basic controller logic for a single route `/server` which contains configuration information to instantiate the Heimdall-Lite frontend as the Heimdall Server frontend instead.

**Module** - `apps/backend/app.module.ts` is the root module of the application, defines what controller to use and what modules to import (including the path to the frontend distribution).

**Services** - `apps/backend/app.service.ts` sets up the logger and some lifecycle hooks.

### Backend High Level Architecture

<p align="center">
  <img src=https://github.com/mitre/heimdall2/assets/13986875/3f3d0122-e8ab-4dc9-9435-2fd5f9ae9b58 />
</p>

</details>
</details>

<details>
  <summary><h2>Server Deployment(s) Diagram</h2></summary>
<p align="center">
  <img src=https://user-images.githubusercontent.com/13986875/150415483-2462f5d2-57b6-45fb-ad07-27fe4755e0f8.png />
</p>
</details>


<details>
  <summary><h2>Server Logic Diagram</h2></summary>
<p align="center">
  <img src=https://user-images.githubusercontent.com/13986875/150212511-95136e6e-ca1a-4193-9002-b7fc81849a3c.png />
</p>
</details>
