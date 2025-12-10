Welcome to the HearthHub wiki!


Sprint 1 plan was to get the project set up, the UI built out, and all the database tables created and relationships established. We ended up getting this done plus a little bit of integration for the sprint 1 presentation.

Sprint 2 was all about taking the UI and implementing endpoints to store data in the database, we spent most of the sprint creating endpoints and then hooking those endpoints up to pull real data from the backend. Our code now functions as it should and there are no more hardcoded values, everything is dynamic and stored in Supabase.

10/03/25  Meeting Notes
In this meeting on 10/03/25 we were able to create the Functional and NonFunctional Requirements for the Hearth Hub Project.  There was a spirited discussion on what stakeholder would be responsible for what actions.  All FR/NR Requirements were loaded into GitHub and the Word Doc was prepared for submission by 10/07/25

10/10/25 Meeting Notes
Next week we need to talk about what we want to have done before presentation 2.  Dade will work on initial project setup with next.js and supabase today.  Probably going to want to set up email for rent payments before we try setting up text messages.  Next presentation is on November 6th

10/17/25 Meeting Notes
In this meeting on 10/17/25 we talked about getting on the same page with software packages such as Intellij Community Edition, Installing Node.JS, and Dade Larsen walked me through the steps necessary to be able to make updates to the Supra Database.  Dade added a extensive writeup in the ⁠file-sharing channel on modifying the env.example file under the node_modules folder  if you need assistance.

10/24/25 Meeting Notes
Nobody showed up to this meeting.  I hung around for 10 minutes then went about my day. - Chris Hassebroek

10/31/25 Meeting Notes
Worked on troubleshooting the platform.  Email sent to Professor by Andrew asking if there is a deliverable due on 11/6/25.  Dade is working on database.  Chris will check back in later Sunday to see what the latest branch is fron Dade then work on the Frontend will begin.  Focus is on creating the Landlord side of the program first.

11/7/25 Meeting Notes
Noah gave Demo of program.  New Main Branch is now the Build-Fake-Variables fork.  Dade is working on the Linkage between the Database and the variables.  We will be using one big database instead of two.  Andrew will work on adding additional firstName, lastName fields to the Create Account.tsx page (thats probably not the actual name).  Lots of getting acclimated with the code.

11/14/25 Meeting Notes
Nobody showed up to this meeting.  I hung around for 10 minutes then went about my day.  I think this was the last warm day of 2025 and everyone was outside. - Chris Hassebroek

11/21/25 Meeting Notes
Chris will get the Delete Account linked up in owners/settings and once done do the exact same thing with the renter/settings view.
Dade is working on creating endpoints for renters/properties and renters/properties/create view.
Andrew is troubleshooting the payments view.
Jordan is going to work with Chris to link endpoints in the renters/properties view with the database.
Noah is going to work on the Application page to link with the database once endpoints are up.
Unit Testing area's for each person
Application - Noah
Properties - Jordan
Payments - Andrew
Database - Dade
Settings - Chris

12/05/25 Meeting Notes
*Owners Application Page - We'll need Review Application and also Approve Application linked to Endpoints
*Renters Browse Properties and Saved Properties will get linked to the database so that LocalStorage is no longer used
*Renters Applications needs some work
*Owners Tennts Page needs some work with the Property ID as a Join.
*Tennant Messages for Both Owner and Renter need to be set up