# State Of The Art Research
## Macro - CV to identify food type & serving size

### Real-Time Mobile Food Recognition System | [method]  
[Source Paper](https://www.cv-foundation.org/openaccess/content_cvpr_workshops_2013/W03/html/Kawano_Real-Time_Mobile_Food_2013_CVPR_paper.html)
submitter: Quinn Spraut

This article outlines a method to recognize food via computer vision in real time. This article is from 2013, so this method is likely outdated by this point, but it is a good example of a model that was able to successfully identify food. We could refer to this method as a starting point if unable to come up with a model of our own.

### Calorie Mama Food AI | [method/competitor]  
[Calorie Mama Homepage](https://caloriemama.ai/)
submitter: Quinn Spraut

![Calorie Mama Logo](https://caloriemama.ai/img/icon_no_shadow.png)
Calorie Mama is a food recognition software, offering both a user-facing app and an API for developers. The Calorie Mama API somewhat accomplishes the goal of recognizing food, albeit quite inaccurately. Our product aims to not only identify the food, but also the serving size of the food. Our product also aims to provide more accuracy for a smaller subset of foods than Calorie Mama, which seems to have a wide breadth of possible foods.

### "They all work...when you stick to them": A qualitative investigation of dieting, weight loss, and physical exercise, in obese individuals | [background]  
[Source Paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2607302/)
submitter: Quinn Spraut

This article outlines the rationale behind people quitting weight loss methods. For our product, we are interested in why people struggle to stick to a diet. Many people state that dieting is difficult not only because of the foods they have to eat, but because it is very difficult to track these foods. Even to a trained eye, serving size estimation is not an easy task. Macro would offer an easier way to stick to a diet that does not involve carrying a food scale everywhere you go.

### Weight Management | [market]  
[Source Site](https://www.bmc.org/nutrition-and-weight-management/weight-management#:~:text=Nutrition%20and%20Weight%20Management&text=An%20estimated%2045%20million%20Americans,lifelong%20treatment%20and%20medical%20care.)
submitter: Quinn Spraut

This site provides some figures that justify the market size for our product. It is estimated that 45 million Americans attempt to go on a diet each year, and Americans spend $33 billion on weight loss products. Since our solution would be a weight loss (or rather, a general nutrition) focused product, we could possibly reach millions of Americans each year who are searching (and willing to pay) for a product which will help them on their journey.

### Computer vision system in measurement of the volume and mass of egg using the disc method | [method]  
[Source Paper](https://iopscience.iop.org/article/10.1088/1757-899X/703/1/012050/pdf)
submitter: Quinn Spraut

This paper outlines a method in which objects with circular cross-sections, such as an egg, can be measured in both mass and volume by computer vision. Density and regression models are used to place discs "inside" of the egg, allowing the model to get a precise estimate of the volume of the egg. This volume metric lends itself to mass estimation. This paper is relevant to our idea as it proposes a method to volume estimation using computer vision. While most foods we are measuring will not be circular like an egg, there is certainly something to learn from this disc model.


### DeepFood: Deep Learning-based Food Image Recognition for Computer-aided Dietary Assessment | [method]  
[Link](https://arxiv.org/pdf/1606.05675.pdf)
submitter: Brandon Feng

Discusses the use of deep learning techniques for dietary measurements based on pictures of food, concepts which could be useful to learn. This paper is particularly relevant because it focuses on dietary assessment, rather than just classification. 

### Food Image Recognition by Personalized Classifier | [method]  
[Link](https://ieeexplore.ieee.org/abstract/document/8451422)
submitter: Brandon Feng

Discusses use of deep convolutional neural networks for food classification, particularly for helping people "develop health eating habits", concepts which could be useful to learn. Although the subject matter deals with classification and thus is less directly relevant than the previously discussed paper, it is also a bit more recent (2018, as opposed to 2015) and so the technology discussed may end up being more useful.

### LogMeal: Artificial Intelligence and Deep Learning Solutions for Food Recognition | [competitor/method]  
[Link](https://www.logmeal.es/)
submitter: Brandon Feng

Provides artificial food intelligence API which we could possible integrate. It could also be a competitor if we choose to try and develop proprietary algorithms.

### Noom: A healthier you, wherever you are | [competitor]  
[Link](https://www.noom.com/#/)
submitter: Brandon Feng

A comprehensive fitness and wellness app which has, among other things, food and exercise tracking functionalities, some/all of which we may wish to incorporate into our own app. However, how direct this competition will be depends on if we decide to go narrow and focus solely on computer vision, or if we decide to make a more holistic fitness app. 


### Passio: Computer Vision and Edge-AI for Enterprise | [method/competitor]  
[Link](https://www.passiolife.com/)
submitter: Brandon Feng

Provides food recognition and nutrition intelligence technology for enterprises through APIs and SDKs. Probably more so an indirect competitor rather than a method because of its enterprise-level focus.

### Foodvisor | Competitive
[Foodvisor](https://www.foodvisor.io/en/)
submitter: Anand Mittal

Foodvisor is an app that allows users to take an image of their plate and get nutritional information about their food. It also offer dieticians that guide dietary goals. However, it requires a premium subscription for many of its services. Therefore, Foodvisor is a paid version of our idea that does not implement the community/meal sharing feature.

### Deep learning and machine vision for food processing: A survey | Method  
[Learning and Vision for Food](https://www.sciencedirect.com/science/article/pii/S2665927121000228)
submitter: Anand Mittal

This paper highlights the importance of deep learning and computer vision in ensuring food quality and optimizing food packaging. It touches upon several features that are helpful in food and quality identification, including size, color, texture, moisture, stem inclusion. All of these features can help in food and nutrient identification.

### Counting Calories with Computer Vision | Market 
[Computer Vision Calorie Counting](https://www.allerin.com/blog/counting-calories-with-computer-vision)
submitter: Anand Mittal

This paper highlights how efficient calorie counting with computer vision can reduce healthcare costs by making it cheaper to collect information on a patient's diet and make monitoring of patient activity by a dietician easier. This is a potential area/user need that we can explore.

### Obesity Prevalence | Market  
[CDC Obesity Facts](https://www.cdc.gov/obesity/data/adult.html#:~:text=Obesity%20is%20a%20common%2C%20serious,from%204.7%25%20to%209.2%25.)
submitter: Anand Mittal

This article highlights the prevalence of obesity in the U.S, which was 42.4% in 2018. Furthermore, it points at specific groups being uniquely affected by obesity because of lack of accessibility to healthy foods. 

### Health Blog | Background
[Truth about Weight Loss](https://healthblog.uofmhealth.org/health-management/weighing-facts-tough-truth-about-weight-loss)
submitter: Anand Mittal

This college blog points to the shocking statistic that approximately 90% of individuals who lose weight end up gaining it back again. The frustration and difficulty in the weight loss process is a large contributor to the inability for indivduals to maintain healthy habits, which is an issue our idea can resolve.

### Lumen | competitive  
[Lumen](https://www.lumen.com/en-us/home.html?&Creativeid=be93bb9f-d362-4050-95a7-0b5a32791816&utm_source=google&utm_medium=cpc&utm_campaign=NA_US_EN_PSearch_AdWords_B_CoreRmkt_Text&utm_content=Lumen_Exact&utm_term=lumen&gclid=CjwKCAjwtfqKBhBoEiwAZuesiJJKpu8Y7FtIs89Ck-J0tsPA62tg_OmGlrkyqCs1s_YAED6NW3ZNVRoCRGAQAvD_BwE&gclsrc=aw.ds)
submitter: Alex Wong

Lumen is tangentially related to the space we are looking at. It is a device that measures your metabolism via an instrument to measure carbon dioxide. That information provides the user with recommendations on diets and food changes necessary for them to achieve their weight loss goals. 

![lumen device](https://assets-global.website-files.com/5d42ce595e4c2ede9efec7cc/60d9c89b9972a5063218f598_homepage-dark-hero-img-min.png)

### ModernFit | competitive 
[ModernFit](https://get.modernfit.com/start?utm_source=Google_Ads&utm_campaign=custom%20meal%20plan&gclid=CjwKCAjwtfqKBhBoEiwAZuesiPCRXuvhKTXVTPXU8zm2vgjF5ipcDaL1TYkXgHdKZwnKGScgCXquMRoCOS8QAvD_BwE)
submitter: Alex Wong

This platform matches individuals with personal trainers and dieticians who, based on the user's stated goals, tailors both a workout regimen and detailed meal plan to achieve the client's health goals. The service also has an extensive database of different meal plan-compliant recipes and foods. 

### LostIt! | competitive  
[LostIt!](https://www.loseit.com/)
submitter: Alex Wong

LoseIt! is a food journal where users manually enter the different foods they eat during the day. However, a difference is that LoseIt! has an extensive library of common foods containing their respective macronutrient amounts, making it easier for users to input their foods rather than calculate/look up each food.

### MyFitnessPal | competitive  
[MyFitnessPal](https://www.myfitnesspal.com/)
submitter: Alex Wong

MyFitnessPal is one of the leading platforms to track calories and general fitness levels. Users manually enter what they are eating and use the app as a food journal. It's similar to what we are doing in helping users lose weight and develop a robust accountability system, but dissimilar in that it's a manual approach. 

### Tech Crunch | competitive 
[Rise](https://techcrunch.com/2014/02/12/rise/)
submitter: Alex Wong

Rise is a platform that uses human dieticians to help a user figure out if the given meal complies with their meal programs instead of using AI. The platform matches users with dieticians who will build out a plan for their clients. Additionally, if the user has any questions about food compliance, they can take a picture and send the dieticians a picture of the food, and the dietician can comment on it. 