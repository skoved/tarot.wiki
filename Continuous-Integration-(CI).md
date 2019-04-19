We're using TravisCI. You can learn more about it [here](https://docs.travis-ci.com/).

The settings for Travis are found in the .travis.yml file. 

Any time a change is made to the master or dev branches of the project, Travis will build the project and run the unit tests.

If the tests fail or the the project cannot be built, travis will send you an email about it. The email will be sent to the address associated with your git account. Instructions for setting and changing your email can be found [here](https://help.github.com/en/articles/setting-your-commit-email-address-in-git).
