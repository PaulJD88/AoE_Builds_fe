# Age of Empires IV Build Explorer

A personal Vue.js project exploring a community-style build-order browser for **Age of Empires IV**.

The idea is to help players browse build-order resources by civilisation and provide a simple form for creating and submitting their own build references.

## What it includes

- **Civilisation navigation** for the eight civilisations represented in the project: Abbasid Dynasty, Chinese, Delhi Sultanate, English, French, Holy Roman Empire, Mongols and Rus.
- **Civilisation-specific views** to organise build information.
- **Build creator form** with fields for civilisation, build name, reference URL and build description.
- **Reusable Vue components**, including civilisation tiles, dropdown navigation and rating-related components.
- **Vue Router** for navigation between views.

## Technology

- Vue.js 2
- Vue CLI 4
- Vue Router 3
- JavaScript
- SCSS
- Font Awesome

## Getting started

You will need Node.js and npm installed.

```bash
git clone https://github.com/PaulJD88/AoE_Builds_fe.git
cd AoE_Builds_fe
npm install
npm run serve
```

The development server will display the local address in the terminal.

Other available scripts:

```bash
npm run build
npm run lint
```

## Project notes

This is an earlier personal development project and should be viewed as a prototype/learning exercise rather than a finished, production-ready service.

The build submission form currently sends data to a local development endpoint at `http://localhost:3000/builds`. A compatible local API is therefore required to exercise that part of the application. No hosted backend or live deployment is provided by this repository.

The project uses Vue 2 and an older Vue CLI toolchain. It has not been presented as a current production stack.

## Repository

[View the source code](https://github.com/PaulJD88/AoE_Builds_fe)
