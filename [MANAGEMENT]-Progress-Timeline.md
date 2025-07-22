# DOSTCore MVP Development Timeline (Angular + Ionic + AWS Amplify)

**Development Period**: July 22 – August 5, 2024  
**Time Allocation**: 6 to 8 hours per day

---

## ✅ Day 1: July 22 (Mon)
- [ ] Set up Git monorepo with Ionic + Angular workspace structure
- [ ] Initialize AWS Amplify project
- [ ] Create Amplify environments (dev)
- [ ] Add authentication (Amplify Auth, Cognito)
- [ ] Setup routing and scaffolding for:
  - [ ] Signup/Login pages
  - [ ] Student Layout Shell
- [ ] Scaffold blank views for:
  - [ ] Dashboard  
  - [ ] Messages  
  - [ ] Announcements  
  - [ ] Application Process  
  - [ ] Profile  

---

## Day 2: July 23 (Tue)
- [ ] Connect Login/Signup forms to AWS Cognito Auth
- [ ] Create authentication service and guards
- [ ] Set up role-based routing
- [ ] Enable page navigation (student layout)
- [ ] Implement dummy content in each page route

---

## Day 3: July 24 (Wed)
- [ ] Build basic student dashboard logic (mock data)
- [ ] Messages page mock-up (with tabs or accordion)
- [ ] Announcements page mock-up (card list)
- [ ] Application Process routing layout
- [ ] Profile page layout setup

---

## Day 4: July 25 (Thu)
- [ ] Connect DynamoDB or Amplify DataStore
- [ ] Setup GraphQL API for storing announcements
- [ ] Fetch & render announcements
- [ ] Create reusable UI components (header, sidebar)

---

## Day 5: July 26 (Fri)
- [ ] Setup messaging structure (mock only)
- [ ] Connect profile fields to AWS
- [ ] Enable profile edit + save (mock/dummy)

---

## Day 6: July 27 (Sat)
- [ ] Implement Application Process form + steps
- [ ] Store application data in backend
- [ ] Setup real-time validation (Amplify functions if needed)

---

## Day 7: July 28 (Sun)
- [ ] Polish layouts using Ionic components
- [ ] Ensure responsive design
- [ ] Add accessibility/ARIA support where possible

---

## Day 8: July 29 (Mon)
- [ ] Integrate S3 for file uploads (application attachments)
- [ ] Connect student uploads to Amplify backend

---

## Day 9: July 30 (Tue)
- [ ] Setup messaging using Amplify PubSub or placeholder
- [ ] Create dummy thread system for students

---

## Day 10: July 31 (Wed)
- [ ] Implement notifications using Amplify
- [ ] Add unread messages/announcement badges

---

## Day 11: August 1 (Thu)
- [ ] Admin-side dashboard scaffolding (minimal shell)
- [ ] Setup routing for admins
- [ ] Basic student list view (dummy)

---

## Day 12: August 2 (Fri)
- [ ] Connect backend to show real student applications
- [ ] Add filters, pagination, and search

---

## Day 13: August 3 (Sat)
- [ ] Admin side message system integration
- [ ] Basic decision tool for applications (Accept, Reject)

---

## Day 14: August 4 (Sun)
- [ ] Conduct end-to-end test
- [ ] Handle edge cases
- [ ] Polish and refactor components

---

## Day 15: August 5 (Mon)
- [ ] Prepare production build
- [ ] Push frontend to Amplify Hosting
- [ ] Final code and repo documentation

---

### Notes
- Use lazy-loading and `@angular/router` route guards
- Keep modular folders under `projects/`
- Use Amplify’s CLI + Console for backend management
- Document everything inside a `/docs` folder
