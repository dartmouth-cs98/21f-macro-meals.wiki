* Sprint #1 Retrospective: 
    * members in attendance:
        ![Selfie](https://i.imgur.com/YVncllP.jpg)
        - [X] Alex
        - [X] Anand
        - [X] Brandon
        - [X] Quinn
    * what worked well
        * Front End connected to API
            * ![Screenshot](https://i.imgur.com/RxrF4PQ.jpg)
        * Flask Server connected to API -> Frontend
            * ![Screenshot](https://imgur.com/Q75MdIL.jpg)
        * Amazon S3 images database created and filled with placeholder data  
            * ![S3 bucket](https://i.imgur.com/aWk9u3R.jpg)

        * S3 Database connected to backend
        * Began building out components of the data view, breaking things down into main and sub components 
        * Designs updated to reflect feedback / new ideas
            * [new form fill out with food journaling](https://imgur.com/a/R7BldHf)
        * Figured out how to get access to the camera through Expo
            * ![Screenshot](https://imgur.com/L4kRIsm.jpg)
    * what didn't
        * CORS restricing responses when connecting S3 to Frontend
            * ![Error Message](https://i.imgur.com/JTpQqyE.jpg)

        * CORS restricting responses when connecting API to DB
            * ![Error Message](https://imgur.com/ftpiWyN.jpg)
        * some styling didn't quite work as planned
    * self assessment on progress
        * We are on track to creating an MVP by the end of the term
        * Estimate: 20% done with MVP
        * We need to flesh out information transfer between the API, Flask, and database
        * We need to iron out bugs w/ regards to information transfer between pieces
        * Weekly goals
          * current week: 
              * Put images in database and flesh out rudimentary learning model with classification and calories estimation
              * Iron out bugs w/ regards to CORS policy
              * Review and design auxilary screens for UI
              * Implementation of UI feeatures like swiping to navigate
              * Rendering of all components properly styled
          * week 8: 
              * Complete working learning algorithm
              * Finalize and implement UI
          * week 9: 
              * Improve learning algorithm accuracy
              * Test application with various foods
              * Begin user testing
          * week 10: 
              * Implement changes from user testing
              * Make iterative improvements as feedback is collected

    * Discussed plan for squashing CORS bugs
    * Discussed a more proactive approach - was a busy week of midterms
    * Discussed how we feel about our current state - overall positive