Check this link for information on Continuous Integration (CI) and Continuous Delivery (CD)

## Environments
We will be creating new instances for each of our environments below:
1. Production: code that users will use
2. Staging: code for us to test and play around with, to ensure that everything is working before we make it public(!)

## Pipeline
1. Push all code to GitHub repo
2. Use Github actions to implement CI pipeline
  1. Each pull request to the master branch will 
    1. Run the CI pipeline
    2. Trigger a Heroku Review app to be built so that we can play around with it :) 
  2. Checks that need to be passed before progressing to the next step:
    1. Pass all tests
    2. At least one approval from another team member
3. Once all tests have passed, run CD pipeline on Heroku
  1. Deploy to our app for users to see!