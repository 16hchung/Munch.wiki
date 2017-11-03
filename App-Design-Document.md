# SCREENS

First time login flow

- No upcoming munch screen (in tab bar controller)
   - center says "you have no upcoming munches. tap this button to get matched!"
- Food preferences
- Spontaneity (when do you want to munch)
- Budget
- Availability
- Login
- Email verification
- Upcoming munch (location, date, time, phone numbers)
- Please wait to get matched (in tab bar controller)

After first time login

- Munch feed (display munches of other people and their pics)
- Munch history
- Past munch detail screen (name of who you munched with, photo, etc._
- Current munch (reveal munch mates, option to take picture, post, share on fb, etc)

# VIEW CONTROLLERS

Login flow

- LoginVC - 6
   - enter stanford email, phone number, name, photo (optional, if omitted use an avatar)
- EmailVerficationVC - 7

Settings

- SettingsOverviewVC
   - profile, preferences, etc
- FoodPreferencesVC - 2
   - entry of food preferences
- AvailabilityVC - 4
   - time slots when available
- Display every time a new munch is requested
- SpontaneityVC - 3
   - ie munch now or schedule?
- BudgetVC - 5

Main screens

- MunchTabBarController
- CurrentMunchVC (center) - 1, 8, 9, 13
- MunchHistoryVC (right) - 11
- PastMunchDetailVC - 12
- MunchFeedVC (left) - 10

# VIEWS

- PastMunchTableViewCell
- FeedMunchTableViewCell
- TimePeriodTableViewCell

# MODELS

Swift

- User
   - userId
   - name
   - email
   - phone
   - foodPreferences (array of FoodPreferences)
   - timeAvailability (array of TimePeriods)
   - pastMunches (array of names, user_ids)
   - currentMunch
- TimePeriod (struct)
   - startDate
   - duration (or endDate)
- FoodPreference (enum)
- Munch
   - munchId
   - users (array of Users)
   - date
   - location
   - status (MunchStatus)
   - MunchStatus (enum) - scheduled, completed, cancelled
- OutgoingRequest
   - requestId
   - user
   - budget (Budget)
   - timeOfRequest
   - Budget (enum)

Firebase structure

- users
   - user_id
      - name: string
      - email: string
      - phone: string
      - food_preferences
         - food_type: bool
      - time_availability
         - time_slot: bool
      - past_munches
         - munch_id
            - user_id: bool
      - current_munch: munch_id
- munches
   - munch_id
   - users
      - user_id: bool
   - date/time
   - location
   - status (scheduled, completed, cancelled)
- outgoing_requests
   - request_id
   - user_id
   - budget
   - time_of_request
   - is_spontaneous
- outgoing_request_timeslots
   - timeslot
      - user_id: bool (if they're available during that time or not)

# HELPERS

- MatchingHelper
   - match new request with any outgoing requests on the server

# SERVICES

- UserService
   - createUser(data)
   - infoForUser(user)
- MunchService
   - upcomingMunchForUser(user)
   - createMunch([requests])
   - cancelMunch(user, munch)
- RequestService
   - createRequest(data) → look through all outgoing request and choose most recent that can be matched
   - updateRequestStatus(status, request)
- YelpService
   - getFoodPlaceWithPreferences(data)

# MILESTONES

(setup)

- [x] Set up firebase (30m)
- [x] Install libraries (30m)

(start on login flow)

- [ ] Food preferences screen (1h)
- [ ] Spontaneity screen (15m)
- [ ] Budget screen (15m)
- [ ] Login screen (2h)
	- [ ] refresh memory (30m)
	- [ ] implement basics (30m)
	- [ ] customize VC layout (1h)
- [ ] Email verification (1.5h)
	- [ ] research how (30m)
	- [ ] implement (45m)
- [ ] User model (15m)
- [ ] User service (2h)
	- [ ] refresh memory (45m)
	- [ ] createUser (1h)
- [ ] Persist user (1h) 
	- [ ] refresh memory on userDefaults (15m)
	- [ ] implement (45m)

(logic for requests)

- [ ] Request model (15m)
- [ ] Request service (1.5h)
	- [ ] refresh memory (30m)
	- [ ] create request (1h)
	- [ ] get requests (1h)
- [ ] Request model: filter requests to see if there's a match - return bool (45m)
(if there are no matches…)
- [ ] Please wait screen, #9 (15m)
(if there are matches)
- [ ] Munch model (15m)
- [ ] Upcoming munch screen (1.5h)
	- [ ] storyboard (30m)
	- [ ] logic (1h)



(optimization - do later)
- [ ] Request service
	- [ ] query for filtered requests (is this possible?)