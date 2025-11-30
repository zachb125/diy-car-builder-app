# DIY Car Builder App

A lightweight mobile app concept for car enthusiasts who prefer DIY builds. The app helps users organize vehicle profiles, find compatible parts and tools, plan upgrades, and track their budget—all in one place.

## Why this matters
Information for specific vehicles is scattered across forums and vendor pages. This project outlines a simple, student-friendly approach to centralize basic fitment guidance, parts lists, and project tracking without relying on expensive shop labor.

## Core Features (Term MVP)
- **Vehicle Profiles:** Save year/make/model and basic specs.
- **Compatibility Lists:** View suggested parts, tools, and general guides.
- **Build Planner:** Plan upgrades and track progress.
- **Budget Tracker:** Record purchases and view totals.
- **Notes & Photos:** Add personal notes and images to each build.

## Platform
- **Primary:** Android (mobile first).
- **Future:** iOS (if time permits).

## Front / Back End (simplified)
- **Front End:** Clean mobile UI, simple navigation, clear labels.
- **Back End:** Basic cloud database to store users, vehicles, parts, and purchases.
- **Focus:** Reliability and ease of use over complex frameworks.

## Screens (wireframe descriptions)
- **Home (Garage):** List of saved vehicles; buttons to Profile, Planner, Budget.
- **Vehicle Profile:** Specs, notes, quick links to parts and guides.
- **Budget:** Table of purchases with totals and categories.
- **Planner:** Checklist of planned upgrades with simple status tags.

## Milestones (Module-based)
1. **Module 1–2:** Outline & wireframes.
2. **Module 3–4:** Vehicle profiles + compatibility pages.
3. **Module 5–6:** Budget + planner features.
4. **Module 7:** Testing, polish, final submission.

## Getting Started (dev placeholder)
- Create a simple mobile project (Flutter or React Native).
- Add screens for Garage, Profile, Planner, Budget.
- Use a basic cloud DB (e.g., Firebase/Firestore) for quick CRUD.

## License
MIT (placeholder)

# DIY Car Builder App

DIY Car Builder is an Android app that helps car enthusiasts plan and track their builds. 
The app focuses on organizing build profiles (track, daily, drift, or show cars), budgets, 
and high-level goals so users can quickly see where each project stands.

---

## Week 6 Status

By Week 6, the app includes:

- **Home screen**
  - Buttons to view existing builds and add a new build.
- **Build list screen**
  - Displays a list of builds using an `ArrayAdapter` and `ListView`.
  - Each item shows the build name, platform, and budget.
- **Add build screen**
  - Form fields for:
    - Build name
    - Platform (car + year)
    - Budget (USD)
    - Goal / usage (track, daily, show, etc.)
  - Input validation and simple feedback using Toast messages.
- **In-memory data layer**
  - A `BuildRepository` singleton stores builds in memory.
  - Seed data is included for testing (e.g., a track BRZ and a daily GR Corolla).

This matches the original concept of a DIY Car Builder app while applying course concepts 
for UI design, layout organization, navigation between activities, and basic data modeling.

---

## Technical Stack

- **Platform:** Android
- **Language:** Kotlin
- **UI:** XML layouts, `AppCompatActivity`, `ListView`, `ArrayAdapter`
- **Architecture (simple for now):**
  - `model/Build` – data class for a car build
  - `data/BuildRepository` – in-memory data store
  - `ui/MainActivity`, `BuildListActivity`, `AddBuildActivity` – UI layer

---

## How to Run

1. Open the project in **Android Studio**.
2. Sync Gradle and build the project.
3. Run on an emulator or a physical Android device.
4. From the home screen:
   - Tap **“View Builds”** to see the sample builds.
   - Tap **“Add New Build”** to create your own build.

---

## Planned Work for Week 8

Planned enhancements for the final submission:

- Persist builds using a local database (e.g., Room) or shared preferences.
- Add a detailed build view with a breakdown of parts and mods.
- Improve layout, spacing, and visual hierarchy to better follow Android UI guidelines.
- Optional: Integrate simple analytics (e.g., total budget across all builds) and export/sharing options.

