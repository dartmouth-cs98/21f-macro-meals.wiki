# Macro Proposal
### Alex Wong, Anand Mittal, Brandon Feng, Quinn Spraut | CS98 21F

[Team Photo](https://imgur.com/a/8MnSJ9H)

## Problem Statement
Counting calories and macros is hard. The difficulty associated with attaining diet-related goals can be demotivating and can prevent individuals from leading a healthy lifestyle.

## Stakeholders
There is a multitude of stakeholders in this project. The most obvious ones would be individuals on the team, each of us has experienced the pain of accurately tracking our nutrition. Many of us have paid and used apps like Noom and other systems to track our food intake with middling success. The second group of stakeholders is individuals who for personal reasons want to live a healthier lifestyle. These individuals like Trader Joe Trent from our user persona, are interested in using the app to help jumpstart a healthy lifestyle regimen. Another group would be individuals who for medical reasons have dietary restrictions or certain nutrition goals where tracking macro intakes is crucial. On the flip side, trainers, coaches, and doctors might find this platform useful as both an individual accounting system to help their clients/patients stick to a meal plan, but with later features be able to set and adjust said schedule seamlessly for their clients. 

In short, the following would be the stakeholders:
1. the founders
2. people with dietary/health needs and goals
3. coaches and trainers (lifestyle capacity) 
4. existing companies benefiting from the status quo
5. dieticians and doctors (medical capacity)

## Proposed Solution
Our proposed solution is a mobile app that given an image of a plate of food to tell users the nutritional breakdown of their meal. We would either use an existing API from a food database or develop a computer vision algorithm to identify the different foods. Ideally, this solution should be an attractive replacement for food scales, food journal apps, and other diet tracking services. 

## Prior Work
Relevant competitiors/API's include Calorie Mama, Foodvisor, and Noom, which offer fitness and wellness services and some of the picture to calorie count functionality. The computer vision techniques to identify volume/size as well as deep learning methods to convert a picture to nutritional information would also be beneficial for us to use.

See our [state of the art research](https://github.com/dartmouth-cs98/21f-macro-meals/wiki/State-of-the-Art-Research) wiki for more information. 

## Impact
The calorie counting and food tracking industry is 2.7 billion dollars. Many services attempt to track or rely on some calorie counter, whether that is a dietician ensuring client compliance or a food journaling app. Additionally, other tangential segments as denoted by products like Whoop, Lumen, and Fitbit also are attempting to answer the same question of developing a more robust health accountability system. The success of the app does have broad impact touching upon the direct dieting industry but could also become an integral part of various other device approaches to accountability. 

## Success Metrics
* Correct identification of food types given a plate with one each macronutrient: carbohydrate, protein, and fat
* Calorie count from the picture with 70% accuracy
* Something that is useful - acts as a functional replacement for a food scale for a basic meal type
* **Stretch Metric:** adoption by Dartmouth athletic teams

## Minimum Viable Product (MVP)
* View which gives user option to take photo, processes photo, and returns calorie/macro count
* View which sums/tracks calorie/macro count over a designated time period (day/week/etc)
* Visualization of calories and macro breakdown.

## Validation 
* Term 1: Determine if product accurately counts calories and macronutrients from a picture of a plate with 1-2 simple foods by comparing to accurate weight scale measurement. Basic user testing to understand user flows.
* Term 2: Test product on a wider range of foods. Food identification and volume accuracy within ~70%. Check product analytics for the active user count and download rates. Perform more extensive user testing.

## Implementation Challenges
* Computer vision: not necessarily an alternative here - just recognizing that CV is hard and will likely require the largest time commitment
* Robustness of existing databases: if existing food APIs/DBs are not robust, it will be incredibly difficult for us to identify food outside of Foco chicken. A potential workaround for this is to create our own DB which the CV model utilizes, but this, as mentioned, will overcorrect for Foco chicken, rice, etc. since that is what we have access to.
* Unknown user behaviors might make us restructure the overall user flow or add needed functionality/screens. A potential workaround might be to look at competing services and identifying their user flows (which most likely have been tested) and building off of that. Also, routine testing with users will highlight any potential problems. 