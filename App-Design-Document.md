## Objective 
GrowMe! is an app that gives people a way to optimize the watering and fertilizing of their plants.

## Audience 
People who want a science-based schedule for their plant care, so they don't have to worry whether their plants are being tended to well enough. Expected demographic: busy adults who like having plants but don't always have enough time to make sure the plants get the exact care they need. Users will use the app on a daily basis; they will be notified to check the app whenever plant care notifications/reminders occur.

## Experience
On first use, users will be presented with an empty list and a button that says "Add a plant!". Upon clicking this, users will be taken through a series of choices describing their plant. They will be informed that the choices will be used to optimize the watering of their plant. After completing the choices, users will be asked to select a name for the plant, and will be provided with an overview of the watering schedule. They will be asked to allow notifications for watering reminders. That will be the end of the first use. The next use will be when users check the first notification and are directed to the app. There, they will see imagery that indicates that one of the plants on the list needs attention. Upon selecting it, they will be presented with watering guidelines/ and helpful tips. From there they can return to the main list or simply close the app. The user should feel like the app is helpful, providing good bite-size reminders and helping them have the kind of plants they've always wanted, but have been too busy to cultivate.

## Technical
### External Services
- The app must connect to a weather API to get local weather data such as humidity, temperature, rain forecast, etc.
- In the future, syncing of plant list with Parse.
  - Accounts?

### Screens
The app starts at a list of plants. If the user is adding a new plant entry, then they are presented with sequential options (single screen? multiple?..at least 2). If a user is editing a plant entry they are presented with one screen (same as end options screen). Thus, at least three screens total.

### View/View Controllers/Classes
- Table view -> plant list
- custom view -> choices
- custom view -> edit plant
- Plant Class

### Data Models
- User | id, username, password, array[plants]
- Plant | {plant data}

## MVP Milestones
### Week 1
- [x] Set up xcode project : <1
- [x] Set up storyboard : <1
- [x] Plants list : 2
  - [x] Write tableview 
  - [x] Be able to add items to tableview
  - [x] Have items store in Realm

### Week 2
- [x] Create choices dialog (+ screens?) : 1
- [x] Create plant edit screen : 1
- [x] Create plant scheduling equation : <1
- [x] Create mini schedule (calendar required? No) : 2

### Week 3
- [x] Add reminders system : 1
- [ ] Add notifications : <1
- [ ] Improve UI : 7

### Week 4
- [ ] Clean up app : <1
- [ ] Test : 3
- [ ] Ship to app store : 1
-- Optional --
- [ ] Add sidebar/area for fertilizing option : 1
- [ ] Add in-app purchases : 1




