# Macro Proposal
### Alex Wong, Anand Mittal, Brandon Feng, Quinn Spraut | CS98 21F

[Team Photo](https://imgur.com/a/8MnSJ9H)

## Problem Statement
Counting calories and macros is hard. The difficulty associated with attaining diet-related goals can be demotivating and can prevent individuals from leading a healthy lifestyle.

## Stakeholders
1. the founders
2. people with dietary/health needs and goals
3. coaches and trainors (lifestyle capacity) 
4. existing companies benefiting from the status quo
5. dieticians and doctors (medical capacity)

## Proposed Solution
We propose a mobile app which uses computer vision to identify food type and serving size by simply snapping a picture of your plate. This would allow individuals to track calories, macros, and other dietary metrics without the need for a food scale.

## Prior Work
Relevant competitiors/API's include Calorie Mama, Foodvisor, and Noom, which offer fitness and wellness services and some of the picture to calorie count functionality. The computer vision techniques to identify volume/size as well as deep learning methods to convert a picture to nutritional information would also be beneficial for us to use.

See our [state of the art research](https://github.com/dartmouth-cs98/21f-macro-meals/wiki/State-of-the-Art-Research) wiki for more information. 

## Impact
The calorie counting and food tracking industry is 2.7 billion dollars. Many services like dietricians and online food journals approach food tracking in an analog mehtod, requiring users to manually upload the exact calorie countm or approximate macro amounts from an existing database.    

## Success Metrics
* Correct identification of food types given a plate with one each macronutrient: carbohydrate, protein, and fat
* Calorie count from picture with 70% accuracy
* Something that is useful - acts as a functional replacement for a food scale for a basic meal type
* **Stretch Metric:** adoption by Dartmouth athletic teams

## Minimum Viable Product (MVP)
* View which gives user option to take photo, processes photo, and returns calorie/macro count
* View which sums/tracks calorie/macro count over designated time period (day/week/etc)
* Visualization of calories and macro breakdown.

## Validation 
* Term 1: Determine if product accurately counts calories and macronutrients from a picture of a plate with 1-2 simple foods by comparing to accurate weight scale measurement. Basic user testing to understand user flows.
* Term 2: Test product on a wider range of foods. Food identification and volume accuracy within ~70%. Check product analytics for active user count and download rates. Perform more extensive user testing.

## Implementation Challenges
* Computer vision: not necessarily an alternative here - just recognizing that CV is hard and will likely require the largest time commitment
* Robustness of existing databases: if existing food APIs/DBs are not robust, it will be incredibly difficult for us to identify food outside of foco chicken. A potential workaround for this is to create our own DB which the CV model utilizes, but this, as mentioned, will overcorrect for foco chicken, rice, etc. since that is what we have access to.
* Unknown user behaviors might make us restructure the overall user flow or add needed functionality/screens.