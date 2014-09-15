Our release cadence tries for every 8 weeks on Thursdays. The branch for a particular release is cut 10 days prior to that and then rigorously tested. It might be delayed if there are any issues found during testing. Point releases will be done as needed for major bugs.

# Dates

* 3.3.0 Sept 18th 2014 - DELAYED Probably safe to release but we want a few more days of testing in prod on facebook.com for our LTS - [Branch cut Sept 1st 2014](https://github.com/facebook/hhvm/tree/HHVM-3.3)

# Previous Releases

* [3.2.0](http://hhvm.com/blog/5609/hhvm-3-2-0) July 17th 2014
* [3.1.0](http://hhvm.com/blog/5195/hhvm-3-1-0) May 29th 2014
* [3.0.0](http://hhvm.com/blog/4349/hhvm-3-0-0) March 27th 2014
* [2.4.0](http://hhvm.com/blog/3287/hhvm-2-4-0) February 1st 2014
* [2.3.0](http://hhvm.com/blog/2393/hhvm-2-3-0-and-travis-ci) December 13th 2013
* [2.2.0](http://hhvm.com/blog/1301/hhvm-2-2-0) October 17th 2013 

## Why?

At Facebook, HHVM is pushed every 2 weeks (as you can see from the [NEWS](https://github.com/facebook/hhvm/blob/master/hphp/NEWS) file), but having everyone in the world update every 2 weeks would lead to too much testing and churn. After asking around this seems to be a good compromise between churn and getting new features. In the future we could switch to every 6 weeks or 10 weeks or any multiple of 2 that the community likes.

## Can I have it faster?

Sure, you can run `hhvm-nightly` from the same repo. That is rebuilt every night from master.