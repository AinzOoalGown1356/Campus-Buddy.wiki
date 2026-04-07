Sprint 1 Overview

Sprint 1 focused on implementing the core authentication and profile management feature of the Campus Buddy system. The goal was to deliver a working Minimum Viable Product (MVP) that reflects the storyboard flow, including user registration, login, profile setup, and dashboard access.

Challenges

During Sprint 1, the team encountered several technical challenges while implementing the authentication feature.

Supabase Row Level Security (RLS) policies initially prevented user data from being inserted into the database. This required adjustments to permissions and policy configuration to allow authenticated users to create and manage their profiles.

Authentication session persistence also required debugging, as users were not consistently remaining logged in across navigation. This was resolved by properly handling session state and ensuring it was maintained throughout the application lifecycle.

University email domain validation introduced additional complexity. The validation logic needed to be refined to correctly restrict signups to approved university domains while providing clear feedback for invalid inputs.

Finally, frontend routing required iteration to ensure smooth transitions between signup, login, profile setup, and dashboard views. This involved debugging navigation flow and component rendering.

These challenges were resolved through iterative development, testing, and refinement.

Revised Use Case Diagram Sprint 1

The use case diagram remains unchanged from the original design.

The functionality implemented during Sprint 1 fully aligns with the defined use cases, specifically covering account registration, login, email verification, and profile management. These interactions match the expected system behavior outlined in the storyboard.

No modifications to the use case diagram were necessary at this stage.

<img width="1020" height="686" alt="image" src="https://github.com/user-attachments/assets/28c556ae-f444-457d-a5b2-71345a820636" />

Implementation Summary

The following components were developed to support the Sprint 1 MVP:

* Signup.jsx
Handles user registration and enforces university email domain validation.

* Login.jsx
Manages user authentication using Supabase Auth.

* ProfileSetup.jsx
Collects user profile information after account creation.

* ProfileEdit.jsx
Allows users to update their profile information.

* Dashboard.jsx
Serves as the main landing page after successful authentication.

* supabaseClient.js
Configures and exports the Supabase client used for authentication and data operations.

* App.jsx
Defines application routing and controls navigation between views.

* AuthContext.jsx
Maintains global authentication state and session handling across the application.