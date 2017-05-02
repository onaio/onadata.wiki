Contributing Code
=================

Use Test Driven Development
---------------------------

* _any new code must have new tests for all new functionality_
    * it is more efficient to use Test Driven Development
    * write tests before, or as, writing new functionality
    * info on [TDD](http://www.agiledata.org/essays/tdd.html#WhatIsTDD)

Use git branches to write new functionality or bug fixes
--------------------------------------------------------
If you have edit access to the repo simply clone it, if not create a fork. 
Always create a new branch from the latest master and work on a feature or a bug fix branch. Learn more about git branches [here](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell).

Running Tests
-------------

* your branch must pass all tests before it will be merged
    * `python manage.py test`

Submit a pull request against master with your changes
------------------------------------------------------