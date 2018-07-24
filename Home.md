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
Login page: (or Sign Up at the bottom)

### VC3:
Registration page: text-fields for e-mail and password for now. Once user clicks register, they are taken back to the second view controller to log in. 

### VC4:
Empty table view for packages sent out. Synchronized with eBay or manual add. Tab View controller to archive.

### VC5: 
Sent Archive: users will be able to move completed shipment to the Archive, another Table View.


## Other
[Any other frameworks / things we will need? Helpers? Services?]
- Firebase
- eBay API
- Decodable for eBay API
- OAuth
- RESTful 
​
# Weekly Milestone

## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
#### Day 3:
- finish login & registration storyboard flow, no firebase integration or coding involved: 30 minutes
- make VC4 & 5
- install eBay API: 1 hour
- write tableviewcell model with Decodable: 1 hour
- integrate OAuth: 3 hours
#### Day 4:
#### Day 5:
#### Day 6:

​
## Week 5 - Finish Features
#### Day 1:
#### Day 2:
#### Day 3:
#### Day 4:
#### Day 5:
#### Day 6:
#### Day 7:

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