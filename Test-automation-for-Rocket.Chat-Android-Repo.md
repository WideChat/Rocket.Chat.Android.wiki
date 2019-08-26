![GSoC 2019](https://musescore.org/sites/musescore.org/files/Capture%20d%27e%CC%81cran%202016-03-01%2009.48.11_0.png)

# GSoC 2019 Final Submission Report

- **Student**: Govind Dixit
- **Github**: [@GOVINDDIXIT](https://github.com/GOVINDDIXIT) 
- **LinkedIn:** [Govind Dixit](https://www.linkedin.com/in/govind-dixit-58708413a/)
- **Organisation**: [Rocket.Chat](https://rocket.chat/)
- **Mentor**: [Eric Rosenthal](https://github.com/ear-dev), [James Hepburn](https://github.com/jaytat0)

## Project Goal:
*The project goal is to establish a test infrastructure which supports unit testing, UI testing and Integration testing.
Unit tests and UI tests will be written for the android project to test the new features and code changes in the project
before getting merged in the main repository. The goal is to confirm that no new code gets merged unless it passes all the tests
that will be run at build time i.e. the new code works as designed and does not cause any regression issues by breaking other
functionality/tests. The test infrastructure will be designed in a way that adding new tests or updating old test will be easy and it will tell the developer what method or function or Which piece of code is causing the error or tests to fail. So It will be easy
to find the error and the developer can fix that. Proper test automation consists of the generation of test coverage reports as it
helps in identifying the areas of missing test coverage. So the generation of test reports will be done which will help in finding the codebase which is missing test coverage .*

**GSoC Project link**: https://summerofcode.withgoogle.com/projects/#6439263770509312


## My Contributions:

## [Rocket.Chat Android](https://github.com/RocketChat/Rocket.Chat.Android)

- Issues: [Link](https://github.com/WideChat/Rocket.Chat.Android/issues?utf8=✓&q=is%3Aissue+author%3AGOVINDDIXIT)
- Module Wise Pull Requests: [Link](https://github.com/GOVINDDIXIT/Rocket.Chat.Android/pulls?utf8=✓&q=is%3Aissue+author%3AGOVINDDIXIT)
- Complete Pull Request: [Link](https://github.com/RocketChat/Rocket.Chat.Android/pull/2465)
- Commits: [Link](https://github.com/GOVINDDIXIT/Rocket.Chat.Android/commits/develop?author=GOVINDDIXIT)

### Blogs:

- [Unified code coverage for both UI and unit tests](https://android.jlelse.eu/unified-code-coverage-reports-for-both-unit-and-ui-tests-e7c954a4e8ac)
- [How to Unit test private methods in Java and Kotlin](https://medium.com/mindorks/how-to-unit-test-private-methods-in-java-and-kotlin-d3cae49dccd)

### Tests Coverage Reports:
[Coverage Reports](https://govinddixit.github.io/Code-Coverage-Reports/)

### Scope of Future Developments to the project
*All the work planned for this GSoC project is done but there is still a scope of future improvements. Currently Coroutine methods are not unit tested because of the project limitation (Current Codebase doesn't support Coroutine testing) But at the same time all the coroutine methods are very well tested using UI tests. I have built an infrastructure so that writing new tests and updating old tests in future will be easy. The tests are written in such a way that other organisation using Rocket.Chat fork can also use these tests by doing some minor changes.* 

