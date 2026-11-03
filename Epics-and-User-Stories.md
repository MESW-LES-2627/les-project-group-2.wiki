# Epics and User Stories

## EPIC 1: User Identity and Trip Creation

### US-1.1: User Registration and Authentication ([#10](https://github.com/MESW-LES-2627/les-project-group-2/issues/10))

As a **visitor**, I want **to create an account and log in**, so that **my trips and data are saved and only accessible to me**.

**Acceptance Criteria:**
- [x] Given I am on the sign-up page, when I submit a valid name, email and password, then my account is created and I am logged in.
- [x] Given an email that is already registered, when I try to sign up with it, then I see an error and no account is created.
- [x] Given I have an account, when I log in with the correct credentials, then I am redirected to my trips dashboard.
- [x] Given I enter wrong credentials, when I try to log in, then I see an error message and stay on the login page.
- [x] Given I am logged in, when I log out, then my session ends and protected pages redirect me to the login page.

### US-1.2: Trip Creation and Workspace Setup ([#11](https://github.com/MESW-LES-2627/les-project-group-2/issues/11))

As a **user**, I want **to create a new trip with a name, destination and description**, so that **my group has a shared space to plan it**.

**Acceptance Criteria:**
- [ ] Given I am logged in, when I submit the trip form with a name, then the trip is created and I become its organizer.
- [ ] Given the trip name is empty, when I submit the form, then I see a validation error and the trip is not created.
- [ ] Given I just created a trip, when its workspace opens, then I see the sections for dates, map, itinerary and expenses.

### US-1.3: Group Onboarding via Link/Code ([#12](https://github.com/MESW-LES-2627/les-project-group-2/issues/12))

As a **trip organizer**, I want **to share an invite link or code**, so that **my friends can join the trip easily**.

**Acceptance Criteria:**
- [ ] Given I am the organizer, when I open the trip settings, then I can copy a unique invite link and code.
- [ ] Given a logged-in user with a valid link or code, when they open or enter it, then they are added to the trip as a member.
- [ ] Given a user who is not logged in, when they open the invite link, then they are asked to log in or sign up and are added to the trip afterwards.
- [ ] Given an invalid or revoked code, when a user enters it, then they see an error and are not added to the trip.
- [ ] Given I am the organizer, when I regenerate the invite code, then the previous link and code stop working.

### US-1.4: Manage Trip Members ([#13](https://github.com/MESW-LES-2627/les-project-group-2/issues/13))

As a **trip member**, I want **to see who is in the trip, and to remove members or leave the trip**, so that **the group always reflects who is actually going**.

**Acceptance Criteria:**
- [ ] Given I am a member, when I open the members list, then I see every member and their role.
- [ ] Given I am the organizer, when I remove a member, then they lose access to the trip.
- [ ] Given I am a member who is not the organizer, when I leave the trip, then it no longer appears in my trips dashboard.
- [ ] Given I am the only organizer, when I try to leave the trip, then I am asked to transfer the organizer role or delete the trip first.

### US-1.5: My Trips Dashboard ([#14](https://github.com/MESW-LES-2627/les-project-group-2/issues/14))

As a **user**, I want **to see a list of all my trips and their status**, so that **I can quickly find and open the trip I need**.

**Acceptance Criteria:**
- [ ] Given I am logged in, when I open the dashboard, then I see every trip I belong to.
- [ ] Given a trip in the list, then it shows its name, its dates (or "Dates not set") and its status: Planning, Dates locked or Finished.
- [ ] Given I click a trip, then its workspace opens.
- [ ] Given I do not belong to any trip, when I open the dashboard, then I see an empty state with a "Create trip" button.

### US-1.6: Member Roles and Permissions ([#15](https://github.com/MESW-LES-2627/les-project-group-2/issues/15))

As a **trip organizer**, I want **some decisions to be restricted to organizers**, so that **key decisions are not changed by anyone by accident**.

**Acceptance Criteria:**
- [ ] Only organizers can lock dates, commit pins to the itinerary, remove members and delete the trip.
- [ ] Given I am an organizer, when I promote a member to organizer, then they get organizer permissions.
- [ ] Given a member without permission, when they try a restricted action, then the action is hidden in the UI and rejected by the server.

### US-1.7: Edit Profile ([#16](https://github.com/MESW-LES-2627/les-project-group-2/issues/16))

As a **user**, I want **to edit my display name and avatar**, so that **other members can easily recognise me**.

**Acceptance Criteria:**
- [ ] Given I am on my profile page, when I change my display name and save, then the new name is shown everywhere in the app.
- [ ] Given I upload an image within the allowed size, when I save, then it is shown as my avatar in member lists.
- [ ] Given the display name is empty, when I save, then I see a validation error.

## EPIC 2: Dates and Availabilities

### US-2.1: Propose Candidate Date Windows ([#18](https://github.com/MESW-LES-2627/les-project-group-2/issues/18))

As a **trip organizer**, I want **to propose one or more candidate date windows**, so that **members can say which ones work for them**.

**Acceptance Criteria:**
- [ ] Given I am the organizer, when I add a window with a start and an end date, then it is shown to every member.
- [ ] Given the end date is before the start date, or the start date is in the past, when I save the window, then I see a validation error.
- [ ] Given the dates are not locked, when I edit or delete a window, then the change is shown to every member and availabilities outside the new window are removed.

### US-2.2: Submit Availability & View Overlaps ([#19](https://github.com/MESW-LES-2627/les-project-group-2/issues/19))

As a **trip member**, I want **to mark which days I am available and see everyone's overlaps**, so that **the group can see when most people can go**.

**Acceptance Criteria:**
- [ ] Given candidate windows exist, when I mark days as available or unavailable, then my answer is saved.
- [ ] Given members have answered, when I view the calendar, then each day shows how many members are available and who they are.
- [ ] Given some members have not answered yet, when I view the calendar, then I can see who is still missing.

### US-2.3: Lock Official Trip Dates ([#20](https://github.com/MESW-LES-2627/les-project-group-2/issues/20))

As a **trip organizer**, I want **to lock the final trip dates**, so that **everyone knows when the trip happens and itinerary planning can start**.

**Acceptance Criteria:**
- [ ] Given members have submitted availability, when I select a date range and confirm, then the trip dates are locked and shown to every member.
- [ ] Given the dates are locked, then members can no longer change their availability and the trip status changes to "Dates locked".
- [ ] Given the dates are locked, then one itinerary day is created for each day in the range.
- [ ] Given the dates are locked, when I unlock them and confirm, then members can edit their availability again.

### US-2.4: Automatic Best-Date Suggestion ([#21](https://github.com/MESW-LES-2627/les-project-group-2/issues/21))

As a **trip organizer**, I want **the system to suggest the best dates for the trip**, so that **I don't have to compare everyone's availability by hand**.

**Acceptance Criteria:**
- [ ] Given members have submitted availability, when I open the dates view, then I see the candidate ranges ranked by number of available members.
- [ ] Given two ranges have the same number of available members, then the one with the earliest start date is ranked first.
- [ ] Given a suggested range, then it shows which members cannot attend.
- [ ] Given I choose a suggestion, then it pre-fills the lock dates form (US-2.3).

### US-2.5: Edit Availability Before Lock ([#22](https://github.com/MESW-LES-2627/les-project-group-2/issues/22))

As a **trip member**, I want **to change my availability after submitting it**, so that **it stays correct when my plans change**.

**Acceptance Criteria:**
- [ ] Given the dates are not locked, when I change my availability, then the overlaps and date suggestions are updated.
- [ ] Given the dates are locked, when I open my availability, then it is read-only.

## EPIC 3: Spatial Discovery and Decisions

### US-3.1: Interactive Map & Pin Dropping ([#24](https://github.com/MESW-LES-2627/les-project-group-2/issues/24))

As a **trip member**, I want **to click on the map to drop a pin and propose a place**, so that **the group can see what I am suggesting and where it is**.

**Acceptance Criteria:**
- [ ] Given I open the trip map, then it is centred on the trip destination (Portugal by default).
- [ ] Given I click anywhere on the map, then a form opens to add a name, a description and an optional date.
- [ ] Given I save the form, then the pin is shown on the map to every member.
- [ ] Given I click a pin, then I see its details and who proposed it.

### US-3.2: In-Place Pin Voting ([#25](https://github.com/MESW-LES-2627/les-project-group-2/issues/25))

As a **trip member**, I want **to vote on proposed pins directly on the map**, so that **the group can decide which places to visit**.

**Acceptance Criteria:**
- [ ] Given a proposed pin, when I open it, then I can vote for it or remove my vote.
- [ ] Given I already voted on a pin, when I try to vote again, then my vote is not counted twice.
- [ ] Given a pin has votes, then it shows the vote count and who voted.
- [ ] Given a pin is proposed for a specific trip date, then its votes count for that date only.

### US-3.3: Commit Winning Pin to Itinerary ([#26](https://github.com/MESW-LES-2627/les-project-group-2/issues/26))

As a **trip organizer**, I want **to confirm a voted pin**, so that **it becomes part of the official trip plan**.

**Acceptance Criteria:**
- [ ] Given a proposed pin, when I confirm it, then it changes style on the map and appears in the confirmed spots list.
- [ ] Given a pin is confirmed, then voting on it is closed.
- [ ] Given a pin is confirmed, when I revert it, then it goes back to proposed and voting reopens.

### US-3.4: Categorize Pins ([#27](https://github.com/MESW-LES-2627/les-project-group-2/issues/27))

As a **trip member**, I want **to tag a pin as a Stay, Visit, Activity, Food or Meeting Point**, so that **it is easy to tell what each place is at a glance**.

**Acceptance Criteria:**
- [ ] Given I create a pin, then I must choose one of the categories: Stay, Visit, Activity, Food or Meeting Point.
- [ ] Given pins of different categories, then each category has its own icon and colour on the map.
- [ ] Given I open the map, then a legend explains each category.
- [ ] Given I proposed a pin, when I change its category, then the new icon is shown to every member.

### US-3.5: Edit/Delete Own Pin Proposal ([#28](https://github.com/MESW-LES-2627/les-project-group-2/issues/28))

As a **trip member**, I want **to edit or delete a pin I proposed**, so that **I can fix mistakes or withdraw a suggestion**.

**Acceptance Criteria:**
- [ ] Given I proposed a pin, when I edit its name, description, category or location, then the changes are shown to every member.
- [ ] Given I proposed a pin or I am the organizer, when I delete it, then it is removed together with its votes.
- [ ] Given a pin is confirmed, then only an organizer can edit or delete it.

### US-3.6: Comment on a Pin ([#29](https://github.com/MESW-LES-2627/les-project-group-2/issues/29))

As a **trip member**, I want **to comment on a proposed pin**, so that **the group can discuss a place before voting**.

**Acceptance Criteria:**
- [ ] Given a pin, when I write a comment and submit it, then it is shown under the pin with my name and the date.
- [ ] Given I wrote a comment, when I delete it, then it is removed for every member.

### US-3.7: Search Place by Name ([#30](https://github.com/MESW-LES-2627/les-project-group-2/issues/30))

As a **trip member**, I want **to search for a place by name**, so that **I can drop a pin without having to find it on the map by hand**.

**Acceptance Criteria:**
- [ ] Given I type a place name in the search bar, then I see a list of matching places.
- [ ] Given I select a result, then the map centres on it and the new pin form opens with its name and location filled in.

## EPIC 4: Daily Itinerary and Filtering

### US-4.1: Assign Confirmed Spots to Itinerary Days ([#32](https://github.com/MESW-LES-2627/les-project-group-2/issues/32))

As a **trip organizer**, I want **to assign confirmed spots to specific trip days**, so that **we have a clear day-by-day plan**.

**Acceptance Criteria:**
- [ ] Given the dates are locked and there are confirmed spots, when I assign a spot to a day, then it appears in that day's itinerary.
- [ ] Given a spot is assigned to a day, when I move it to another day, then both days are updated.
- [ ] Given confirmed spots that are not assigned to any day, then they are shown in a separate "Unassigned" list.
- [ ] Given the dates are not locked yet, then assigning spots to days is not available.

### US-4.2: Filter Map View by Day & Auto-Fit Bounds ([#33](https://github.com/MESW-LES-2627/les-project-group-2/issues/33))

As a **trip member**, I want **to filter the map by itinerary day**, so that **I can see only what is planned for that day**.

**Acceptance Criteria:**
- [ ] Given I select a day, then only the spots assigned to that day are shown on the map.
- [ ] Given a day is selected, then the map zooms and pans to fit all of its spots.
- [ ] Given I select "All days", then every confirmed spot is shown again.

### US-4.3: Events Timeline View ([#34](https://github.com/MESW-LES-2627/les-project-group-2/issues/34))

As a **trip member**, I want **to see a chronological timeline of all trip events**, so that **I get an overview of the whole trip at a glance**.

**Acceptance Criteria:**
- [ ] Given the itinerary has events, when I open the timeline, then the events are grouped by day in chronological order.
- [ ] Given an event in the timeline, then it shows its time, name and category.
- [ ] Given I click an event, then the map opens centred on that spot.
- [ ] Given a trip day has no events, then it is still shown as an empty day.

### US-4.4: Schedule and Reorder Events Within a Day ([#35](https://github.com/MESW-LES-2627/les-project-group-2/issues/35))

As a **trip organizer**, I want **to set a start time for each event and reorder events within a day**, so that **the daily plan reflects the real order of activities**.

**Acceptance Criteria:**
- [ ] Given an event in a day, when I set its start time, then the day's events are sorted by time.
- [ ] Given events without a start time, when I drag them to a new position, then the new order is saved and shown to every member.

### US-4.5: Filter Map by Category ([#36](https://github.com/MESW-LES-2627/les-project-group-2/issues/36))

As a **trip member**, I want **to filter the map by pin category**, so that **I can quickly find, for example, only places to eat**.

**Acceptance Criteria:**
- [ ] Given I select one or more categories, then only pins of those categories are shown.
- [ ] Given a category filter and a day filter are both active, then only pins matching both are shown.

## EPIC 5: Shared Expenses and Debt Confirmation

### US-5.1: Log a Shared Expense ([#38](https://github.com/MESW-LES-2627/les-project-group-2/issues/38))

As a **trip member**, I want **to log an expense I paid and choose who it is shared with**, so that **the cost is split fairly among the group**.

**Acceptance Criteria:**
- [ ] Given I am in a trip, when I submit an expense with a description, an amount greater than zero, the payer and the participants, then it is saved.
- [ ] Given I do not change the participants, then the expense is shared by every member.
- [ ] Given an expense is saved, then it is split equally among the participants and each one sees their share.
- [ ] Given I am the payer or the organizer, when I edit or delete the expense, then the balances are updated.

### US-5.2: View Simplified Debt Settlements ([#39](https://github.com/MESW-LES-2627/les-project-group-2/issues/39))

As a **trip member**, I want **to see who owes whom with as few payments as possible**, so that **settling up is simple**.

**Acceptance Criteria:**
- [ ] Given the trip has expenses, when I open the balances view, then I see the net balance of every member.
- [ ] Given the balances, then I see the smallest list of payments needed to settle every debt.
- [ ] Given an expense is added, edited or deleted, then the settlements are recalculated.
- [ ] Given any set of expenses, then the amounts are rounded to cents and the balances add up to zero.

### US-5.3: Mark Settlement Payment as Paid ([#40](https://github.com/MESW-LES-2627/les-project-group-2/issues/40))

As a **trip member**, I want **to mark a debt as paid and have the receiver confirm it**, so that **everyone knows which debts are already settled**.

**Acceptance Criteria:**
- [ ] Given I owe a member money, when I mark the payment as paid, then it is shown as "Pending confirmation".
- [ ] Given a payment to me is pending, when I confirm it, then it is shown as "Paid" and the balances are updated.
- [ ] Given a payment to me is pending, when I reject it, then it goes back to unpaid.

### US-5.4: Custom Expense Split ([#41](https://github.com/MESW-LES-2627/les-project-group-2/issues/41))

As a **trip member**, I want **to split an expense by custom amounts or percentages**, so that **expenses that are not shared equally are still split fairly**.

**Acceptance Criteria:**
- [ ] Given I log an expense, then I can choose between an equal split, custom amounts or percentages.
- [ ] Given custom amounts, when they do not add up to the total, then I see a validation error.
- [ ] Given percentages, when they do not add up to 100%, then I see a validation error.

### US-5.5: Link Expense to Itinerary Event ([#42](https://github.com/MESW-LES-2627/les-project-group-2/issues/42))

As a **trip member**, I want **to link an expense to an itinerary event**, so that **it is clear what each payment was for**.

**Acceptance Criteria:**
- [ ] Given I log an expense, then I can optionally choose the itinerary event it belongs to.
- [ ] Given an event has linked expenses, when I open the event, then I see its expenses and total cost.

### US-5.6: Expense History per Member ([#43](https://github.com/MESW-LES-2627/les-project-group-2/issues/43))

As a **trip member**, I want **to see the history of expenses I paid or took part in**, so that **I understand how my balance was calculated**.

**Acceptance Criteria:**
- [ ] Given I open my expense history, then I see every expense I paid or took part in, with the date, amount and my share.
- [ ] Given my expense history, then I see the total I paid and the total of my shares.

## EPIC 6: Notifications and Preferences

### US-6.1: In-App Notifications ([#45](https://github.com/MESW-LES-2627/les-project-group-2/issues/45))

As a **trip member**, I want **to be notified about important trip changes**, so that **I don't miss proposals, decisions or payments that involve me**.

**Acceptance Criteria:**
- [ ] Given a new pin is proposed, the dates are locked or someone marks a payment to me as paid, then I receive an in-app notification.
- [ ] Given I have unread notifications, then a badge shows how many there are.
- [ ] Given I click a notification, then it is marked as read and I am taken to the related page.

### US-6.2: Member Preferences ([#46](https://github.com/MESW-LES-2627/les-project-group-2/issues/46))

As a **trip member**, I want **to share my budget and the types of activities I prefer**, so that **the group can plan a trip that suits everyone**.

**Acceptance Criteria:**
- [ ] Given I am in a trip, when I set my budget range and preferred activity categories, then they are saved for that trip.
- [ ] Given members have set preferences, when I open the trip overview, then I see a summary of the group's preferences.

