# SPRINT3Summary

## UI / Storyboard Sketches
Below are the storyboards and UI sketches for the features implemented in Sprint 3:

- **Recipients in Events View**
  ![RecipientsInEventsView](https://github.com/user-attachments/assets/9d6c8eda-512a-422e-866b-93c5fb8adda2)

- **Add Gifts in Events View**
  ![EventGiftLofi](https://github.com/user-attachments/assets/9cfddf63-f053-4b85-9393-a69dceaf1cce)

- **Application Flow Diagram**
  <img width="2916" height="3767" alt="Giftwise Flow Diagram" src="https://github.com/user-attachments/assets/a2bc8d3b-6f12-4bbd-af54-58bda6ad3558" />

- **Figma UI Inspirations**
  <img width="880" height="691" alt="UI_Inspo1" src="https://github.com/user-attachments/assets/22c771a7-31ba-4d28-9a92-efca2f070303" />
  <img width="824" height="693" alt="UI_Inspo2" src="https://github.com/user-attachments/assets/d10955c0-70b6-4c1f-81ca-6fa524b14b3a" />
  <img width="866" height="693" alt="UI_Inspo3" src="https://github.com/user-attachments/assets/f8b897b5-e12e-4144-8099-dba2fe09e244" />

---

## Iteration Summary

### Feature Completion
- List of selected features for Sprint 3:
  - Edit Recipient Profile Info
  - Add Recipients to Events
  - Reset Password Ability
  - Sign Up & Log In using Gmail
  - Sign Up & Log In using GitHub
  - Clean up redundant information in recipients show view
  - Add Event-Independent Gifts Recipients
  - Generate AI Gift Ideas (Event-Independent Gifts)
  - Add Event-Dependent Gifts for Recipients
  - Generate AI Gift Ideas (Event-Dependent Gifts)
  - Manage Archive of Gift Ideas for Recipients
  - User Interface Complete Transformation
  - Improve Code Coverage of Tests
  
- **Summary:**
  All planned features for Sprint 3 were implemented successfully. The team delivered a fully functional version of the application, including both event-independent and event-dependent gift management, AI-generated gift suggestions, and enhanced recipient handling. Comprehensive testing coverage was achieved, and the application was deployed to Heroku. Overall, the app is now user-friendly, visually polished, and fully operational for end-to-end workflows.

---

### Problems / Issues Encountered
- Manual execution of RSpec and Cucumber tests before each merge was time-consuming and error-prone.
- Some edge cases and interdependencies between features caused unexpected bugs to appear after we thought the relevant code was complete.

---

### Mitigation Actions for Future Iterations
- Adhere to TDD more rigorously - write more tests before coding the feature implementation.
- Be more mindful of edge cases when implementing new features, and use TDD to address these.
- Utilize GitHub Actions to automatically enforce CI testing before merging.
- Be more consistent in storyboarding & sharing lofi plans with the team before working on a feature.

---

### Deployment / Technical Updates
- Sprint 3 code successfully deployed to Heroku.
- Git tag `selt2025_sprint3` applied to match deployed version.
- All testing completed successfully.
- Test coverage verified using SimpleCov.

---

## Conclusion
- **Sprint Outcome:** Sprint 3 successfully advanced the application to a fully functional, user-ready state. Key features were implemented, tested, and deployed, improving usability, maintainability, and scalability. Lessons learned during testing, integration, and deployment have strengthened workflows and code quality. The team is now better prepared for future iterations, with robust processes for feature development, testing, and deployment.