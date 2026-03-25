# BDJ-Karukera-
An association site, for students and collaborators, enabling them to easily navigate through the platform, in order to be updated. 

## Target User
Students and Collaborators of the association, but also potential members. 

## Features

### Must Have
- Feature 1: An informative home page, with a clear slogan and CTA buttons "Join Now" and "Rules"
- Feature 2: Navigation Bar in order to surf through the different pages. 
- Feature 3: Community page, for the users to publish their ideas/suggestions.
- Feature 4: Games page, for general video games, board games sessions, and tournaments. 

### Should Have
- Feature 5: A dark/light mode, for the users. 
- Feature 6: Translation button, French/English. 

### Could Have
- Feature 7: Authentification page for the members, only they can edit the community page.
- Feature 8: Registration for events. 

## Data Model
- **User**: name, email, role (member vs visitor), preferences (theme + language), and registered Events (list of event IDs).
- **Posts**: (Community page): id, authorId, content, createdAt, status (published/pending).
- **Games/Events**: id, title, type (video game / board game / tournament), date, slots, registeredUsers.
- **Preferences**: live on the User object, we're not seperating the entities for dark mode and language since they're just two fields (theme: light/dark,language:fr/en).

## Tech Stack
- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS
- Deployed on Vercel

## Design
https://www.figma.com/design/2Ww00tqkHHOJhv64TnlCHi/BDJ-Karukera?node-id=0-1&t=cVt0aRmoGVB2kWaD-1

## Live Demo
[Vercel URL will go here]
