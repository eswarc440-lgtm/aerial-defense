# Aerial Defence — Decision Support

A simulated, defensive-only command-centre dashboard concept exploring AI-assisted decision support, explainable prioritisation and human review in an air-defence context.

The project is a visual software prototype. It is not an operational defence system and must not be used to direct real-world weapons, targeting or engagement decisions.

## Project intent

- Present a command-centre style dashboard.
- Explore AI-assisted prioritisation as a decision-support concept.
- Keep human verification central to the workflow.
- Communicate simulated status and analysis through a dark, data-oriented interface.

The repository metadata identifies this as a simulated defensive-only dashboard. Specific capabilities should be verified in the application source; no real-world targeting or weapon-control capability is claimed here.

## Technology

- React 19
- TypeScript
- Vite
- Recharts
- Lucide React
- Google GenAI SDK dependency

## Run locally

Prerequisites: Node.js and npm.

~~~bash
git clone https://github.com/eswarc440-lgtm/aerial-defense.git
cd aerial-defense
npm install
npm run dev
~~~

Create a local environment file only if required by the current source. Never commit API keys or credentials. Verify that secrets are not already tracked before relying on .gitignore protection.

## Build

~~~bash
npm run build
npm run preview
~~~

## Responsible-use note

This is a simulated software demonstration for interface and AI decision-support exploration. It is not validated for real-world safety-critical use.
