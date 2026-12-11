# Restore Hope Inc.

The Restore Hope Mentorship Hub is a web application developed as 
part of the Hack4Impact Bootcamp at the University of Maryland. 
The project is a simulated nonprofit software development experience 
inspired by Restore Hope for Women's mission and mentorship needs.

The platform provides a centralized space for administrators, mentors, 
and mentees to manage mentorship pairings, set goals, assign action 
items, log meetings, and track progress. Administrators can facilitate 
mentor-mentee matching based on shared interests and availability.

Built using React, TypeScript, Tailwind CSS, Firebase Authentication, 
and Cloud Firestore, the project demonstrates full-stack development, 
database management, role-based access control, and collaborative 
software engineering.

The purpose of this project is to provide bootcamp participants with 
hands-on experience developing technology for nonprofit organizations 
while practicing technical collaboration and 
user-centered design.

**Disclaimer:** This project was developed independently for 
educational purposes. Restore Hope for Women was not involved in 
its development, is not aware of the project, and has not officially 
endorsed or adopted the application.


## Team

| Role | Member |
| --- | --- |
| Product Manager | Devraj Patel |
| Tech Lead | Armitta Nafisi |
| Designer | Shayla Chelliah |
| Engineer | Karthik Kumar |
| Engineer | Christa Mathew |
| Engineer | Sanika Shah |

## What you can do

| Role | Features |
| --- | --- |
| Admin |  Manage mentors and mentees, create and manage pairings, filter potential matches by shared interests and availability, assign action items, and monitor mentorship progress.|
| Mentor | Manage personal profile, view assigned mentee, create and manage goals, assign action items, log mentorship meetings, and track mentee progress. |
| Mentee | Manage personal profile, view assigned mentor, create and track goals when paired, view assigned action items, and monitor personal progress. |

## Local setup

### 1. Install dependencies

From the repository root, run:

```
npm install
```

### 2. Configure Firebase

Create a development project in the Firebase console:

1. Register a web app in **Project settings** and copy its Firebase configuration.
2. In **Authentication → Sign-in method**, enable **Email/Password**.
3. Create a **Firestore** database

Create a `.env` file in the root of the repository and fill in the values from the Firebase web app configuration:

```
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

### 3. Start the app

```
npm run dev
```

Open the local URL printed by Vite (`http://localhost:5173`). 

### 4. Set up an account

1. Open the application using the local URL provided above.
2. Navigate to the Sign Up page.
3. Enter your account information and create an account.
4. Complete the required profile and registration information.
5. Log in using your registered credentials.
6. Access the dashboard and features associated with your assigned role.


## Verify the main workflow

1. **Admin:** Log in to the admin dashboard, view registered mentors and mentees, filter potential matches by shared interests and availability, create a pairing, and assign action items.

2. **Mentor:** Log in to the mentor dashboard, update your profile, view your assigned mentee, create goals and action items, log meetings, and track mentorship progress.

3. **Mentee:** Log in to the mentee dashboard, update your profile, view your assigned mentor, access assigned action items, create goals once paired, and track your progress.

## npm scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server and automatically opens the login page (`/login`) in the browser. |
| `npm run build` | Compiles TypeScript and generates an optimized production build using Vite. |
| `npm run lint` | Runs ESLint across the project to identify code quality issues and enforce coding standards. |
| `npm run preview` | Serves the production build locally for testing before deployment. |


## Firestore

The Firestore database uses four collections:

| Collection | Contents |
| --- | --- |
| `users` | User profiles, authentication UIDs, assigned roles (admin, mentor, or mentee), contact information, interests, availability, and mentorship pairing information. |
| `actionItems` | Assigned tasks, task descriptions, due dates, completion statuses, and associated mentorship pairings. |
| `goals` | Mentorship goals, goal descriptions, target dates, progress, and associated users. |
| `meetings` | Mentorship meeting records, meeting dates, descriptions, and associated mentors and mentees. |

## About our Code

| Path | Contents |
| --- | --- |
| `src/App.tsx` | Defines application routes, manages navigation between pages, and handles role-based access and protected routes. |
| `src/pages/` | Contains the application's main pages, including login, signup, user profiles, registration, admin dashboard, mentor-mentee matching, goals, and action items. |
| `src/components/` | Contains reusable UI components, including navigation bars, buttons, forms, cards, filters, and progress indicators used throughout the application. |
