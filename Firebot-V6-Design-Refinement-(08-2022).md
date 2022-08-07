**Package updates since design doc:**
- Electron v11 -> v20
- Webpack v4 -> v5

**Backend:**
- Use internal HTTP API & websocket to communicate with frontend to make translation to web hosted version easier
- NestJS?
- Adopt some level of domain driven design?
  - Define our ubiquitous language
  - Determine app layers
    - API
    - Domain
    - Infrastructure

**Frontend:**
- Drop blueprintjs. We can just roll our own custom react UI components built entirely with TailwindCSS + Headless.UI. 

- Consolidate all pages for triggers (Commands, Events, Timers, Preset Lists, etc) under a single pages called "Triggers"
  - Creating a new trigger ask what type first then displays options specific to that trigger
  - Allow user to group and organize triggers in whatever fashion they want. 
  - This would enable the User to group anything together and easily turn things off and on all at once.

**Actions:**
- Rename Effects to Actions
- Improve UI for actions, especially for nested ones like Random, Sequential, etc.

**Misc:**
- Avoid modals, especially nested ones.

