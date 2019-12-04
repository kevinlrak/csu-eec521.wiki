Checkout out out [User Guide](https://github.com/kevinlrak/csu-eec521/wiki/User-Guide).

# Found a bug?
Please feel free to report issues on https://github.com/kevinlrak/csu-eec521/issues

# Code Quality
Note that Doxygen generated documenation is available via the [GitHub Pages](https://kevinlrak.github.io/csu-eec521/main_8cpp.html).

Every effort was made to ensure this is high quality software. This includes:
* Ensuring external dependencies are encapsulated, so that replacing them has minimal impact on the DRESS code.
* Using Continuous Integration via GitHub integration with TravisCI ([report](https://travis-ci.com/kevinlrak/csu-eec521))
  * Ensuring that new code changes successfully build before merging them into the master branch.
  * Running Static Analysis via OCLint ([report](https://kevinlrak.github.io/csu-eec521/oclint.html)) to find defects and ensure compliance with best practices
  * Providing future capability for automated unit testing, integration testing, and regression testing.

# Future Work
* Setup google-test in TravisCI as per this guide: http://david-grs.github.io/cpp-clang-travis-cmake-gtest-coveralls-appveyor/

# Design
Note: Some of the following has changed in response to [Change Requests](https://github.com/kevinlrak/csu-eec521/wiki/Change-Requests)

The original technology stack of DRESS:

![DRESS TechStack](https://raw.githubusercontent.com/kevinlrak/csu-eec521/master/design/eec521_techstack.png?token=ACEG5O7A2MK7ZHFZ24FHH7S56CS5W)

The original architecture of DRESS:

![DRESS Architecture](https://raw.githubusercontent.com/kevinlrak/csu-eec521/master/design/dress.svg?token=ACEG5OYFPETNBLSRWGR2SYS56CTDK&sanitize=true)

DRESS Timeline Gantt Chart:

![Gantt Chart](https://raw.githubusercontent.com/kevinlrak/csu-eec521/master/design/DRESS_GANTT.png)