# Firebase Agent Skills - Developer Onboarding

Welcome to the **Firebase Agent Skills** repository! This document provides a quick overview for developers and contributors to understand what this codebase offers and how to use it.

## 1. What functionality is provided?

This repository contains a collection of **skills for AI coding agents**. These skills help AI agents understand and work with Firebase more effectively. A "skill" is essentially a packaged set of instructions, workflows, and guidelines (following the [Agent Skills](https://agentskills.io/home) format) designed to give agents deep, context-aware knowledge about Firebase.

The skills covered include:
- **`firebase-basics`**: Foundational setup, initialization, authentication (for the CLI), and project management workflows for Firebase.
- **`firebase-auth-basics`**: Guides for setting up Firebase Authentication (user sign-in, user management, identity providers like Google/Facebook, security rules).
- **`firebase-app-hosting-basics`**: Guides for deploying and managing modern, full-stack web applications (Next.js, Angular, etc.) using Firebase App Hosting.
- **`firebase-firestore-standard` / `firebase-firestore-enterprise-native-mode`**: Basics for interacting with Firestore.
- **Other Firebase services**: E.g., Data Connect, Functions, Genkit, Hosting basics, Security Rules auditing, etc.

## 2. What dependencies are needed and how are they installed?

To fully leverage these skills and the Firebase environment, the following dependencies are required:

### Firebase CLI
Agents and users interact with Firebase heavily through the Firebase CLI.
- **Requirement:** The latest version of Firebase Tools.
- **Installation / Usage:** Agents are instructed to always use `npx -y firebase-tools@latest` (e.g., `npx -y firebase-tools@latest --version`, `npx -y firebase-tools@latest login`) rather than the raw `firebase` command to ensure they are using the up-to-date version.

### Agent Skills CLI
Used for installing the skills themselves into your local environment or specific agent folders.
- **Installation:** `npx skills ...` (e.g., `npx skills add firebase/skills`).

### Firebase MCP Server
Used to enable direct API interaction between the Agent and Firebase (e.g., fetching Crashlytics logs).
- **Configuration:** Typically configured in the agent's MCP settings, using:
  ```json
  "firebase": {
    "command": "npx",
    "args": ["-y", "firebase-tools@latest", "mcp"]
  }
  ```

## 3. How can the skills be distributed to various agents?

Skills are distributed via multiple channels depending on the agent being used:

1. **Agent Skills CLI**: The primary way to install skills for most popular tools.
   ```bash
   npx skills add firebase/skills
   ```
2. **Gemini CLI Extension**: This repository is configured as a Gemini CLI extension.
   ```bash
   gemini extensions install https://github.com/firebase/skills
   ```
3. **Claude Plugin**: Installed via the Claude plugin marketplace.
   ```bash
   claude plugin marketplace add firebase/skills
   claude plugin install firebase@firebase
   ```
4. **Manual Setup (for Cursor, Windsurf, GitHub Copilot)**:
   You can clone the repository and copy/symlink the `skills/` directory into the specific agent's instruction folders (e.g., `.cursor/rules/`, `.windsurfrules/`, `.github/copilot-instructions.md`).

## 4. How is user login supported?

There are two layers of "login" supported and guided by this repository:

### Developer Login (Firebase CLI Authentication)
To allow the CLI (and the agent) to perform operations like deploying or setting up projects, the developer must be authenticated.
- Managed by `firebase-basics` skill.
- The agent instructs the user to run `npx -y firebase-tools@latest login`. For remote environments (no browser), `npx -y firebase-tools@latest login --no-localhost` is used.

### End-User Login (App Authentication)
For the actual application being built, the agent uses the `firebase-auth-basics` skill to implement authentication for the app's users.
- Provides instructions for initializing the Auth service (`getAuth()`).
- Covers implementing various identity providers (Email/Password, Google Sign-in, Facebook, Apple, etc.) using the client SDKs.
- Includes guidance on handling tokens and securing data using Firestore Security Rules via `request.auth`.
