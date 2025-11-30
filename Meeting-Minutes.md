# Client Meeting Minutes

**Schedule:** Biweekly, starting Jan 24 \
**Dates:** Jan 24, Feb 7, Feb 21, Mar 6, Mar 20 \
**Length:** Each meeting is ~30 minutes

## Client Meeting #1 – Jan 24, 2025
* Introduced team and stakeholder.
* Client presented the Community app idea and we discussed potential features.
* Explored use cases: Lost & Found, hazard reporting, and local events.
* Stakeholder liked the idea of map-based pins and real-time updates.
* MVP defined: Lost & Found, Hazard Reporting, Event Sharing via map pins.
* Action: Team to begin database schema planning and setup basic project infrastructure on GitHub.

## Client Meeting #2 – Feb 7, 2025
* Presented early-stage wireframes and proposed navigation flow.
* Stakeholder reviewed planned features and encouraged starting with a minimal, functional version.
* Demonstrated working user authentication using Expo and Supabase.
* Discussed backend simplification by removing Node.js and focusing fully on Supabase services.
* Action: Finalize database tables, continue frontend integration for user auth and report submission.

## Client Meeting #3 – Feb 21, 2025
* Demoed the Lost & Found form and successful pin placement on the map.
* Stakeholder was impressed with progress; requested adding image upload and categorization.
* Reviewed early mobile layout and responsiveness.
* Action: Add Supabase image storage, integrate category filters, and begin hazard reporting module.

## Client Meeting #4 – Mar 6, 2025
* Demoed the Hazard Reporting feature with severity levels.
* Walked through the newly implemented Events tab and discussed user flow for event creation.
* Stakeholder requested improvements to icon visibility and filtering radius.
* Action: Finalize events feature, polish pin icons, and implement distance-based filtering.

## Client Meeting #5 – Mar 20, 2025
* Final walkthrough of all core features: Lost & Found, Hazard Reporting, and Event Pins.
* Radius filter and optional image uploads were demonstrated.
* Stakeholder approved the current version for final presentation and submission.
* Action: Perform code cleanup, finalize documentation, and prepare presentation/demo.

## Client Meeting #6 – September 8th, 2025
* Talking about gaols for final semester
* Discussion around scalability (spread out pins)
* Action: Really focus on UI, make it consistent and user friendly

## Client Meeting #7 – Sep 22, 2025
* Presented major UI overhaul: new sign-up, forms, and settings pages (COM-73, COM-79).
* Client appreciated the consistent color scheme and layout improvements.
* Discussed integrating distance unit preferences and conversion options.
* Action: Continue polishing user experience and update map icons for better visibility.

## Client Meeting #8 – Oct 6, 2025
* Demonstrated authentication flow improvements and welcome screen.
* Showed progress on enhanced color consistency and theme file (COM-80, COM-81).
* Client emphasized onboarding clarity and branding tone.
* Action: Add tooltips or brief onboarding steps for new users; finalize consistent font and icon sizes.

## Client Meeting #9 – Oct 20, 2025
* Reviewed updated UI components and authentication polish.
* Stakeholder approved visual improvements and smoother transitions between screens.
* Began discussion on preparing for final demo and scalability testing.
* Action: Conduct small-scale performance tests, fix minor navigation bugs

## Client Meeting #10 – Nov 17, 2025
* Demonstrated new pin detail view functionality and update/delete features (COM-81).
* Showed refactored reports functionality with improved code organization.
* Client requested better visual feedback when interacting with pins on the map.
* Discussed push notification implementation and user preferences.
* Action: Continue work on notification system, test pin interaction improvements across devices.

## Client Meeting #11 – Nov 27, 2025
* Showcased moderation and pin reporting feature for community safety (COM-103).
* Demonstrated expandable images functionality for better user experience.
* Client praised the moderation tools as critical for platform integrity.
* Discussed app configuration updates and final UI component enhancements.
* Reviewed overall progress and timeline for final presentation.
* Action: Polish remaining UI elements, finalize documentation.

---

# TA Meeting Minutes

**Schedule:** Every 3 weeks, starting Jan 24 \
**Dates:** Jan 24, Feb 14, Mar 7 \
**Length:** Each meeting is ~30 minutes

## TA Meeting #1 – Jan 24, 2025
* Presented initial project idea, user stories, and target use cases.
* TA advised focusing on building the MVP early and iterating.
* Approved tech stack: React Native (Expo) and Supabase.
* Emphasized importance of documenting weekly progress in the project wiki.
* Action: Set up Expo project, initialize GitHub repository, and begin basic page structure.

## TA Meeting #2 – Feb 14, 2025
* Walked through fully functional user authentication using Supabase.
* Discussed backend table structure and how reports were being stored and retrieved.
* TA recommended implementing a testing plan early and ensuring consistent code documentation.
* Action: Begin test cases for core API functions and add comments to improve code readability.

## TA Meeting #3 – Mar 7, 2025 (Code Review)
* Presented real-time pin interaction on the map for all report types.
* TA reviewed the codebase, confirming it was well-structured and readable.
* Pipelines demonstrated using GitHub Actions for CI/CD, including linting, Expo Doctor, and type checking.
* Received feedback to update the wiki with testing and usage documentation.
* Action: Improve documentation, finalize features, and prepare final presentation slides.

## TA Meeting #4 – Sep 8, 2025
* Reviewed app after summer break; discussed fixing issues caused by new Expo version.
* TA recommended modernizing UI and improving consistency across pages.
* Action: Prioritize UI polish and branding improvements before adding new features.

## TA Meeting #5 – Sep 29, 2025
* Demoed redesigned forms, filters, and top menu bar (COM-73, COM-79).
* TA was satisfied with progress; advised adding QA for upcoming presentation.
* Action: Add more testing in all areas of our app (unit and integration)

## TA Meeting #6 – Oct 20, 2025
* Presented welcome page implementation and onboarding flow (COM-92).
* Demonstrated pin selection improvements - unselecting when clicking off pins (COM-80).
* TA reviewed marker constant extraction for better code organization (COM-81).
* Action: Continue refactoring efforts, add more comprehensive tests, document in wiki.

## TA Meeting #7 – Nov 3, 2025
* Showcased report refactoring with improved data structure and pin details functionality.
* Demonstrated update and delete features for user-created pins.
* Demonstrated notification feature
* TA emphasized need for more up to date documentation
* Action: Continue last few bug tickets and update wiki

## TA Meeting #8 – Nov 17, 2025
* Final meeting before presentation; demonstrated moderation and pin reporting system.
* Discussed final presentation structure and recommended emphasizing testing methodology. Discussed progress on publishing app
* Action: Finalize presentation highlighting testing and moderation features, push app to the google play store (App Store in the near future)

---

# Team Meeting Minutes

**Schedule:** Biweekly, starting Jan 24 \
**Dates:** Jan 24, Feb 7, Feb 21, Mar 6, Mar 20 \
**Length:** Each meeting is ~30 minutes

## Team Meeting #1 – Jan 24, 2025
* Assigned technical roles: frontend, backend, DevOps, and documentation.
* Set up GitHub repository and project board.
* Chose Supabase as backend and initialized Expo React Native project.
* Action: Begin scaffolding UI and connect Expo to Supabase project.

## Team Meeting #2 – Feb 7, 2025
* Finalized Sign In and Sign Up flows using Supabase Auth.
* Created initial database tables: users, reports, and media.
* Implemented secure login and tested basic authentication flow.
* Action: Connect map component to reports and implement Lost & Found feature.

## Team Meeting #3 – Feb 21, 2025
* Completed Lost & Found feature with pin placement and dynamic loading.
* Added optional image upload using Supabase Storage.
* Began Hazard Reporting module and defined icon types for various hazard levels.
* Action: Add filtering capability for report types and integrate geolocation.

## Team Meeting #4 – Mar 6, 2025
* Hazard and Event pins fully functional and stored in Supabase.
* Integrated radius distance filtering for nearby reports.
* Implemented forums page button, comments on pins, and account settings screen.
* Action: Finalize UI styling, polish UX, and write test cases for endpoints.

## Team Meeting #5 – Mar 20, 2025
* Completed testing and bug fixes for all major features.
* Final integration of forum navigation, pin filters, and image uploads.
* Focused on preparing pitch deck, finalizing README and code comments.
* Action: Merge final pull requests, run CI/CD pipeline checks, and prepare for submission.

## Team Meeting #6 – Sep 5th, 2025
* Have to fix app (new expo version)
* Update UI to be more modern and consistent 
* Make the app feel more branded (sign up page)

## Team Meeting #7 – Sep 19, 2025
* Fixed broken pins and map interactions (COM-71, #30).
* Implemented new Forums and Details pages (COM-73, #33).
* Improved add-item functionality and layout consistency.
* Action: Refine filter bar design and integrate new settings UI.

## Team Meeting #8 – Oct 3, 2025
* Finalized authentication flow and implemented Welcome page (COM-92, #44).
* Standardized color usage across the project (#46–#47).
* Cleaned up redundant code and organized components.
* Action: Run UI/UX review, ensure accessibility (contrast, text size), and test on physical devices.

## Team Meeting #9 – Oct 17, 2025
* Reviewed CI/CD updates and package.json cleanup (#49–#50).
* Discussed optimizing asset loading and testing new builds on Expo Go.
* look into deploying the app onto the App Store 
* Continue work on notification feature (larger than previously expected)
* Action: Prepare for QA presentation.

## Team Meeting #10 – Oct 31, 2025
* Successfully implemented push notifications system (COM-27, #54).
* Completed comprehensive unit testing suite (COM-30, #52).
* Demonstrated report pin details button and refactored reports functionality (#55–#56).
* Added update and delete features for user-created pins (#57).
* Action: Expand test coverage with integration tests, begin planning e2e testing strategy.

## Team Meeting #11 – Nov 14, 2025
* Implemented end-to-end testing framework and initial test cases (#53).
* Completed category refactoring from "safety" to "hazard" for clearer terminology (#59).
* Enhanced authentication flow and updated UI components (#60).
* Discussed deployment strategy and scalability concerns for final presentation.
* Action: Continue e2e test expansion, document testing methodology, prepare moderation feature implementation.

## Team Meeting #12 – Nov 28, 2025
* Finalized moderation and pin reporting feature for content safety (#61).
* Implemented expandable images functionality for better UX (COM-103, #62).
* Completed final app configuration updates and UI polish.
* Conducted full app walkthrough and identified minor bug fixes needed.
* Reviewed final presentation structure and assigned presentation roles.
* Action: Fix remaining bugs, finalize presentation slides, complete final report documentation, practice demo presentation.
