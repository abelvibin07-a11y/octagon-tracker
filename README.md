# Octagon Computer Centre Tracker — NIT Trichy

A real-time, serverless web app to track and monitor computer seat availability at the Octagon Computer Centre, NIT Trichy. Built entirely on the **AWS Free Tier** to solve the everyday campus hassle of finding a free system across labs.

**Live Demo:** [https://octagon-tracker.amplify.app] (https://octagon-tracker.amplify.app)

## Architecture & Tech Stack
* **Frontend:** Hosted on **AWS Amplify** (`index.html`) with a clean, responsive UI featuring NIT Trichy maroon/cream branding, Light/Dark mode, and dynamic lab tabs generated directly from the database.
* **API:** **AWS Lambda** (Python via Function URL) with CORS and server-side validation.
* **Database:** **Amazon DynamoDB** (`OctagonPCs` table) as the **single source of truth**, syncing live with the frontend every 15 seconds. Adding a new computer or lab only requires adding an item to DynamoDB—no code changes or redeployments needed.

## Key Highlights
* **1-PC-per-Roll-Number Lock:** Enforced on both the frontend and Lambda backend so a single student can't hold multiple systems at once.
* **4-Digit PIN Verification:** Students sign in with their 9-digit Roll Number and a 4-digit PIN, which is re-verified before claiming, modifying, or freeing a system.
* **Smart Status & Break Rules:** PCs can only be set to **On Break** (with an auto-expiring countdown timer) while currently **In Use**, and active status buttons are automatically disabled to prevent accidental clicks.
* **Optimistic UI Updates:** Actions reflect instantaneously in the browser while syncing to DynamoDB in the background, with automatic rollback if a request fails or is rejected.
