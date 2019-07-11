### Tests

* If you are adding new functionality, then you must also write a new test for that functionality
* Tests never output to `console.log`.
* If a pull request fixes something then a test needs to pass when it was failing before. If no test exists, then it needs to be written and included in the pull request.
* Write out in prose what a thing (e.g. component) should do, and test against that enumerated behavior. In order of importance, tests are;
  - Functional
  - Framework/library specific
  - Stylistic
* We will conduct an audit of tests every six months, to identify and remove stale tests, and highlight and add new tests where missing

### Pull requests and code review

* We aim to keep pull requests under 400 lines of code. Research suggests that 400 lines of code is the maximum that someone can review in an hour, and that the quality of a review deteriorates significantly after one hour of attention.
  - If a pull request exceeds 400 lines of code changes then, either; a) provide documentation on how to review the code, or, b) schedule meting time to review the code with other developers
* Standard for code review is for two developers and one designer to sign off on all pull requests before merge.
  - If a pull request is fewer than 100 lines of code, it only needs one developer to review
  - If a pull request is more than 400 lines of code, it needs three developers to review
* We aim to review and merge all pull requests of fewer than 400 lines of code within one day.