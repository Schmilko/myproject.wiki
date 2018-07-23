# My App Name
[1-2 sentence description of the app]
X is a package tracking management app at its core. Users will be able to sync their e-mail accounts with the app to fill in tracking numbers they want to input automatically. A complete build would also be able to take other information about the packages, such as the vendor, the item, price, etc. Its main feature is its option to also track packages sent out to buyers and other non-business-related recipients, making it suitable for small businesses and eBay sellers. This  definitely would not be competition to an inventory management software like ShipStation, but could serve as a cheaper, much smaller-scale alternative. 

## Audience
[Who cares/uses it? why?]
​ - new small businesses (e.g. dropshippers): warehouse managers and other related staff to easily track packages together; new small businesses also would not want to build their own management software or pay a subscription fee for a web-based tracking service.

 - eBay users (vendors and buyers): confirm when packages have been delivered to their buyers and keep tabs on the ones they buy
 
## Experience
A user opens the app... [complete this thought]
VC1: a short overview of how to use the app and two buttons, one for Sign-Up (probably just with google and maybe one other mail service for now as I will need users' emails to automatically fill in tracking) and Login.


​
# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]
Package:
- trackingNumber: probably string, depends on how it's formatted in e-mail
- deliveryStatus: String
- dateShipped: Date
- userDescription: String
- receiverAddress: String
- itemName: String


## Views
[What custom views do we need to create? Include pictures of your prototypes/sketches!]
TableViewCell for displaying each package, probably will only need 1 type for now
Add button brings up popup view to fill in some info like tracking
​
## Controllers 
[What controllers will we need? What will they do?]
1 controller for each

### VC2: 
Deliveries: go to empty table view with nav bar that has the title "Deliveries" has add button to manually add tracking number where it asks for basic info, and on the top left "Sync" to sync with e-mail. Tab view controller you can switch to VC3.

### VC3:
Empty table view for packages sent out. Button to manually add shipments. Sync would need to be figured out later as a stretch goal.

### VC4: 
Sent Archive: users will be able to move delivered shipments that they sent to the archive or delete them. 

### VC5:
Delivered archive:  users will be able to move shipments they received to the archive or delete them. 

## Other
[Any other frameworks / things we will need? Helpers? Services?]
- Firebase
- Sign-Up with Google
- Parse to find shipping confirmations in Google
- Since many apps already have the above automization option, there might be a service that already does it.
- tracking API 

​
# Weekly Milestone

## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- finish model for 1 shipment - 1 hour
- finish VC2 & VC3 with an archive option that doesn't do anything
- manual add - half day
- use tracking API to check for status - 1.5 days
- Firebase for accounts connected by signing up with e-mail, people should be able to log onto another phone and see the shipments - 3.5 days
- Establish how sync is going to be implemented and have a specific idea of what's going to be used - half day

​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
#### Finish sync: most important thing for week 5 besides FB - 3.5 days
- Finish Firebase - half day
- Finish overview VC and make it initial VC - half day
- Do archive view controllers - 1 day
- Finish API

​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- Make a minimalist UI - 2 days
- Finish any unfinished features - 2 days
- Fix bugs, make apps run smoothly - 1
- Submit to appstore - half a day