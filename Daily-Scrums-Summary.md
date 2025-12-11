# HearthHub Project - Daily Scrum Summaries (Full Semester)

## Week 1: September 16-18, 2025 - Team Formation & Initial Planning

### Team Setup
- **Team Members:** Jordan (Lead), Dade (Backend), Noah (Frontend), Chris (UI/Frontend), Andrew (Integration)
- Submitted team formation documents
- Created Discord server for communication

### Progress
- Jordan submitted team formation docs
- Initial project concept discussed: Property management software for small landlords (2-20 properties)
- Core features identified:
  - Create property listings
  - Accept and screen applications
  - E-sign and store leases
  - Collect rent electronically
  - Send automated rent-due reminders

### Tech Stack Discussion
- **Frontend:** Next.js with Tailwind CSS
- **Backend:** Supabase, Next.js
- **Integrations:** Stripe (payments), Dropbox Sign (e-signing)
- **Communication:** SendGrid/Twilio for reminders

### Presentation Planning
- Decided to record individual 2-3 minute videos instead of live presentation
- Noah created initial presentation slides

### Timeline Established
- **September:** Set up project, submit software requirements (Oct 2)
- **October:** Build listings, applications, lease e-signing
- **November:** Add payment features, reminder functions, testing
- **December:** Polish product, peer review, ship final package (Dec 11)

---

## Week 2: September 18-19, 2025 - Presentation Development

### Progress
- **Noah:** Created presentation template with basic structure
- **Chris:** Added "Why" slide and market analysis, cleaned up slides
- **Andrew:** Filled out Weekly Timeline in presentation
- **Jordan:** Defined MVP features and tech stack

### Key Decisions
- Keep project simple with 5 core features
- Decided on tenant contact portal vs. full tenant dashboard
- Determined applicant portal approach for easier development

### Blockers
- Team members coordinating schedules (Jordan works 4:20-10pm daily)
- Discussion about presentation format (video vs. live)

---

## Week 3: October-November Gap - Limited Activity

### Notes
- Large gap in chat history between September and November
- Assumed team was working on individual components
- First presentation likely completed and submitted

---

## Week 4: November 1-3, 2025 - Second Presentation Prep

### Progress
- **Chris:** Updated page.tsx with Header/Footer wrapper, renamed hero.tsx to start-page.tsx, added text boxes and buttons
- **Noah:** Extensive frontend work (not yet pushed to GitHub)
- **Dade:** Offered to help Chris with Supabase database connection

### Planning
- Discussion about second presentation format (video compilation again)
- Meeting scheduled for Friday before Monday presentation deadline

### Blockers
- Merge conflicts starting to appear
- Need to coordinate on pushing changes more frequently

---

## Week 5: November 3-5, 2025 - Major Frontend Push & Conflicts

### Progress
- **Noah:** 
  - Created interface for main page
  - Built navigational menu
  - Created separate sections for renters and owners
  - Added sample data for natural feel
  - **Reverted changes** due to conflicts

- **Chris:**
  - Working on database integration for start-page.tsx
  - Needed help sending variables to Supabase

- **Dade:**
  - Created all database tables
  - Started filling in columns for each table
  - Removed deploy button

### Key Decisions
- Team agreed to review Noah's fork in Friday meeting before merging
- Established need to push changes more frequently to minimize conflicts

### Blockers
- Merge conflicts between Chris and Noah's work
- Coordination needed on class names for database

---

## Week 6: November 4-7, 2025 - Database Integration & Branch Management

### Progress
- **Dade:**
  - Set up all database tables
  - Began API work to connect frontend
  - Discussed consolidating building/unit tables into single properties table

- **Noah:**
  - Reverted conflicting changes
  - Prepared demo of new interface for team meeting
  - Branch "Build-Fake-Variables" created with new interface

- **Chris:**
  - Continued work on Supabase linkage
  - Added firstName/lastName field suggestions

### Key Meeting (11/7)
- Noah demoed new program interface
- **Decision:** Made "Build-Fake-Variables" fork the new main branch
- Using one consolidated database instead of multiple separate ones
- Andrew assigned to add firstName/lastName fields to Create Account page

### Personal Note
- Jordan shared family health issues (grandfather passed, mother had heart surgery)
- Team expressed support and understanding

### Next Steps
- Sunday 11/9 meeting at 5PM to review presentation
- Each member to own 2-3 minutes of presentation

---

## Week 7: November 8-10, 2025 - Presentation Week

### Progress
- **Chris:**
  - Cleaned up code with comments
  - Updated hard-coded variables to Omaha market data
  - Removed redundant Sign Up button from left sidebar

- **Dade:**
  - Confirmed both sign-up entry points should remain
  - Code review and suggestions

- **Andrew:**
  - Working on Stripe payment integration
  - Created payment page and success page
  - Needed more time to complete integration

- **Noah:**
  - Recorded and compiled presentation video
  - Set up shared presentation link for team contributions

### Key Meeting (11/9 4PM)
- Team met to coordinate presentation
- Vision discussed: Separate payment page, analytics for owners, database linkage

### Presentation Notes
- Extended deadline to November 12th
- Team decided to submit compiled video
- Each member contributed 2-minute segment

### Blockers
- Andrew's Stripe integration not fully operational yet

---

## Week 8: November 10-14, 2025 - Post-Presentation & Feature Development

### Progress
- **Andrew:**
  - Completed Stripe payment integration
  - Posted Stripe keys to file sharing
  - Hard-coded $2300 payment (needs dynamic pricing)
  - Added test card functionality

- **Noah:**
  - Encountered JWT expiration error on new desktop
  - **Resolved:** System clock issue (with Claude's help!)
  - Set up new development environment

- **Dade:**
  - Got payments working with Andrew's integration
  - Deleted and recreated Noah's test account
  - Reviewed payment page functionality

- **Chris:**
  - Pushed Renters Message view - "View button" now functional
  - Working on localStorage for Favorites feature

### Key Meeting (11/13)
- Live demo during class Zoom call
- Only 3 of 7 groups submitted videos
- Professor said project "looked good"

### Tech Discussion
- Clarification on localStorage vs database storage
- Chris implemented Favorites using localStorage (not database connected yet)

### Blockers
- Build error with Stripe integration initially
- GET /apartments/1 500 error discovered

---

## Week 9: November 14-18, 2025 - Settings Pages & API Development

### Progress
- **Dade:**
  - Created API endpoint: `/api/owner/settings`
  - Functional GET endpoint for user data
  - POST request working for settings updates
  - Investigated GitHub Pages hosting options
  - Fixed upsert issue in route.ts

- **Chris:**
  - Implemented Owner Settings page with GET/POST functionality
  - Added Update Password button (functional)
  - Requested DELETE account endpoint
  - Working on Tenant settings page (copy-paste not straightforward)

### Blockers
- POST initially not updating database (Row Level Security policy issue)
- Chris out of town for Thanksgiving - limited availability
- Struggled with JSON format for Employment Info and References

### Key Learnings
- CamelCase formatting critical for database operations
- Need to handle INT vs STRING vs JSON object types carefully

---

## Week 10: November 18-22, 2025 - Settings Completion & Message System

### Progress
- **Dade:**
  - Fixed POST request for settings
  - Created DELETE account endpoint
  - Added logout functionality to delete account flow
  - GET, POST, and DELETE for tenant completed

- **Chris:**
  - Completed Owner Settings page (100% functional)
  - Delete account working for owners
  - Working on Renter Settings with JSON fields
  - Identified redundant "Create Account" entry points

- **Noah:**
  - Added "New Message" button for both owners and renters
  - Fixed View Conversations button for dark/light mode
  - Changed "Hey, email" to "Hey, first_name" using database
  - Pushed changes to new branch

### Key Decisions
- Remove buffer pages - go straight to dashboards from Owner/Renter tabs
- Combine repetitive information on landing page instead

### Testing Discussion
- Team decided on **Vitest** instead of JUnit (better for Node.js/Next.js projects)
- Noah created `all_unittest` branch with Vitest setup

---

## Week 11: November 23-25, 2025 - Properties & Applications

### Major Progress
- **Dade & Noah:**
  - **Properties creation working!**
  - **Property viewing functional!**
  - Noah working on applications system
  - Removed buffer page between dashboards

- **Chris:**
  - Fixed Tenant profile page - GET and POST working
  - Completed Employment fields for renters
  - Renter Profile page 100% complete
  - Renter Settings page completed (copy-paste job successful)

### Key Features Completed
- Owner Settings (100%)
- Renter Profile (100%)
- Renter Settings (100%)
- Property creation and viewing

### Tech Stack
- Vitest branch created for unit testing
- All testing infrastructure in place

### Humor Note
- Team enjoying dummy data (Chris's fake address: "123 Fake Street")

---

## Week 12: November 25-December 2, 2025 - Filtering & Property Details

### Progress
- **Chris:**
  - Built filtering system for Renters Properties page:
    - Bedrooms filter (completed)
    - Bathrooms filter
    - Property Type filter
    - Square Footage filter
    - Max Rent filter
  - Added "Clear Fields" button to reset filters
  - Real-time filtering operational
  - Identified "View Details" dead page issue

- **Dade:**
  - Cleaned up filtering code
  - Added bathrooms filter
  - Created endpoint for individual property details
  - Working on lease end date handling
  - Decided on 12-month default lease from move-in date

- **Noah:**
  - Fixed dropdown menus for dark mode
  - Created basic Property Details page for renters
  - Acknowledged chaotic week (business buyout)

### Key Decisions
- Lease length: Default to 12 months from move-in date
- Property details page structure established
- Need separate page.tsx for property details

### Blockers
- Dropdown menus not working in Dark Mode (Noah fixing)
- View Details button leading to dead page

---

## Week 13: December 2-5, 2025 - Images, Tenants & Final Features

### Progress
- **Dade:**
  - Created Edit Property page (recycled from Add Property)
  - Got tenant endpoint working
  - Copied property view details to owner side
  - Created POST endpoint for lease agreement data
  - Working on Accept/Reject applications functionality

- **Chris:**
  - **Images feature completed!**
  - Created "images" bucket in database
  - Implemented image upload with thumbnails
  - Added ImageGallery to Property Details page
  - Property Details page functional on renter side

- **Noah:**
  - Created Property Details page (basic version)
  - Asked about adding property images for visual appeal

- **Jordan:**
  - Researching free hosting options
  - Found services that auto-pull from Git repo
  - URL would be: `[hosting-service][website-name].com`

### New Requirements Identified
- Form page needed for lease agreement data:
  - Monthly rent, security deposit, move-in date, lease start/end, tenant name, property address
- Owner-side application review page needed
- Property images storage solution

### Team Coordination
- Chris pushing team to prioritize: **7 days to deadline**
- Focus on 100% functional app over nice-to-haves
- Jordan encouraged to help with coding vs. hosting if time-constrained

---

## Week 14: December 5-10, 2025 - Final Sprint & Documentation

### Progress
- **Dade:**
  - Replaced Messages tab with email form to landlord
  - **Shipped major features - PROJECT DEMO READY**
  - Updated README.md
  - Added email integration:
    - EMAIL_USER: hearthhubrealestate@gmail.com
    - EMAIL_PASSWORD and APP_URL environment variables
  - Working on remaining dark mode menu fixes

- **Chris:**
  - Completed Property Details page with image gallery
  - Started **Final Project Documentation** (shared Word doc)
  - Created GitHub Wiki documentation structure
  - Identified sections needing team input (highlighted yellow)
  - Property images fully functional on View Details page

- **Jordan:**
  - Working on website deployment
  - Fixing deployment errors
  - Addressing API key configuration for hosting
  - Note: Deployment creates clone in personal GitHub

- **Noah:**
  - Available for tasks
  - Assigned to fix remaining dark mode issues
  - Supporting team as needed

### Current Status
- **PROJECT IS DEMO READY** 🎉
- Documentation in progress
- Deployment being finalized
- Meeting scheduled: 12/11 at 2:30 PM

### Environment Setup Required
Team members need to add to `.env.local`:

### Final Week Tasks
- Complete documentation
- Finalize deployment
- Final demo preparation
- Peer review
- **Ship final package by December 11th**

### Other Notes
- Quiz due on December 10th
- Team handling final stretch well despite time pressure

---

## Summary Statistics

### Total Duration
September 16 - December 11, 2025 (12 weeks)

### Key Milestones
1. **Week 1:** Team formation, MVP defined
2. **Week 2:** First presentation completed
3. **Week 5:** Major frontend architecture established
4. **Week 7:** Second presentation delivered
5. **Week 8:** Stripe integration operational
6. **Week 9-10:** Settings pages completed
7. **Week 11:** Properties and applications functional
8. **Week 12:** Filtering system implemented
9. **Week 13:** Image uploads working
10. **Week 14:** Project demo-ready, documentation phase

### Features Completed
- ✅ User authentication (owners & renters)
- ✅ Property creation and management
- ✅ Property filtering (bedrooms, bathrooms, type, sqft, rent)
- ✅ Image uploads and galleries
- ✅ Application system
- ✅ Settings pages (owner & renter)
- ✅ Profile management
- ✅ Stripe payment integration
- ✅ Email notification system
- ✅ Dark/light mode UI

### Tech Stack Final
- **Frontend:** Next.js, React, Tailwind CSS
- **Backend:** Supabase, Next.js API routes
- **Testing:** Vitest
- **Payments:** Stripe
- **Storage:** Supabase buckets (images)
- **Email:** Gmail SMTP
- **Hosting:** Vercel

### Team Contributions
- **Dade (Backend):** Database architecture, API endpoints, integrations
- **Noah (Frontend):** UI components, dark mode, navigation
- **Chris (UI/Frontend):** Settings pages, filtering, image uploads, documentation
- **Andrew (Integration):** Stripe payment system
- **Jordan (Team Lead):** Project management, deployment, coordination