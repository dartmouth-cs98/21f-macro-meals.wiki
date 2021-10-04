# First Team Meeting Worksheet

[Team Photo](https://imgur.com/sZjPRxG)

## Team Members Present

* Alex Wong
* Brandon Feng
* Anand Mittal
* Quinn Spraut


## I. Identify a Common Vision
- learn on common foods
- more accurate than other services
- algorithm learn to identify foods you eat commonly than a single model for the whole population
- ability for coaches to set macro levels (future feature)
- user can outline different foods
- gallery of other users' foods for inspiration (instagram but for food which is still instagram)
- diet recommendations based on the foods you are eating

### Commonalities
- Food & Health
- Fitness - treating nutrition, working out, etc. into a lifestyle rather than a hobby
- Computer Science
- ML, backend, data, UI/UX

### Inspiration
- Arnold
- Not bringing scale everywhere I go
- Convenience & accuracy - making health easier
- Helping people with dietary restrictions.

### Problems of Interest
- We want to be like Arnold. 
- Making fitness accountability as easy as possible
- Counting calories and macros is really hard, inaccurate, and inconvenient. It can make nutrition very intimidating.

### Identify
- Tracking calories and macros, essentially creating a robust accountability system. 


## II. Narrow In
- Creating a robust health and fitness accountability system.
- Building a platform that makes it easy to accomplish nutrition related goals.

### Problem Statement
- The difficulty associated with attaining diet-related goals is demotivating.

### Rephrase
- How might we make it easier for individuals to achieve their dietary goals?


### Reframe
1. How might we help diabetics better monitor sugar intakes?
1. How might we help pro-op patients better comply with doctor's instructions?
1. How might we facilitate trainer-trainee interaction and monitoring?
1. How might we incentivize individuals to lead a healthy lifestyle through nutrition?
1. How might we create a fitness/food social media community?

### Choose
Our group discussed how all of these reframes could be extensions of the same basic idea - an app that makes it really easy to identify your food. Thus, the main idea we want to pursue first is an app which identifies foods through computer vision to facilitate an easier way to monitor nutritional intake.

#### Coolness
- This is a product we would all use
- There are many routes/applications for the idea
- It would lower the barrier to entry to a healthy lifestyle

#### Challenges
- Computer vision (identification of food type and volume)
- Accuracy of predictions
- Staying patient while our model learns

#### Success
- Something that functionally replaces a food scale for at least one type of food (ie. chicken) *would be way cooler if it identified many foods*

## III. Survey the State of the Art
- [noom](https://www.noom.com/#/), provides calorie tracking and coaching
- [lumen](https://www.lumen.me/shop?gclid=CjwKCAjwzOqKBhAWEiwArQGwaAG56uRzipQJxMSbuLQyEC4rdoYCsXLnurkezk9gnhKWowZjLhM__RoCStAQAvD_BwE), metabolism tracker and weight manager
- [caloriemama.ai](https://caloriemama.ai/) - food ai api - able to recognize food but not serving size
- [foodvisor](https://www.foodvisor.io/en) - picture estimation of calories and diet recommendations
- [bitesnap](https://play.google.com/store/apps/details?id=ai.bite.biteapp&hl=en_US&gl=US) - picture to calories/nutrient information
- [loseit](https://www.loseit.com/snapit/) - picture to calories/nutrient information

### Similar Goals
- Yes, there are many products both directly and indirectly tackling the issue of health and fitness accountability.

### Differences
- Our approach focuses on providing accuracy over breadth - we want to ensure that the foods that a user consumes the most are accurately measured rather than being able to identify an enormous quantity of unique foods
- Our approach focuses on building a lifestyle rather than simply counting calories
- Our approach provides macronutrient/sugar content/other specialized measures - other platforms only provide calorie estimates
- Our approach is highly individualized to distinct types of meals eaten by distinct individuals 

### Inspiration

- Foodvisor accomplishes what we are attempting to build but compromises on accuracy for breadth. It also has a premium service that presents a barrier to entry that we are attempting to remove for individuals seeking a healthy lifestyle

- CalorieMama is in the same vein as Foodvisor, but mostly provides an API for food recognition rather than a platform