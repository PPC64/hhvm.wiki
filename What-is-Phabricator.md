# What is Phabricator?

Phabricator is a software development collaboration tool and includes features such as code review and repository browsing. Facebook runs a Phabricator instance at [reviews.facebook.net](https://reviews.facebook.net/), which is where all pull requests on GitHub get sent to be reviewed by the HHVM team.

When you submit a pull request to HHVM, you will notice a comment from [facebook-github-bot](https://github.com/facebook-github-bot) appear shortly after, with a link to a newly-created Phabricator review:

![fb-gh-bot](https://cloud.githubusercontent.com/assets/496145/6087482/e9b265bc-ae43-11e4-83b0-b11dbbd3998e.png)

### Registering on Phabricator

You do not have to register for Phabricator, although in order to discuss changes this allows you to directly converse with the change reviewers. To register, simply click the "standby" icon top right of Phabricator, and register using your GitHub account - this allows all future changes from your account to be created in your name (rather than facebook-github-bot). This means that when you go to [reviews.facebook.net/differential/query/authored/](https://reviews.facebook.net/differential/query/authored/), you will see all your changes in one place.

### What should my "Test plan" be?

You might notice the following message on your review:

![no-test-plan](https://cloud.githubusercontent.com/assets/496145/6103967/13009e80-b041-11e4-915c-a21e5029ac70.png)

If your change is fully covered by new/changed unit tests, you don't need to worry about this field.

If your change is not covered by unit tests, this field should:

* explain why it **cannot** be covered by automated tests
* give enough information for someone unfamiliar with the subsystem to test the change fully, and understand what they're testing

## Getting a change accepted

_Need to write this section..._

### If the reviewer asks for changes

_Need to write this section..._

### Adding reviewers

_Need to write this section..._

### How the test runs work

_Need to write this section..._