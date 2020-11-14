# Code Review Checklist

## Clarity

* Code is `easy` to read
* `Classes` and `Function` should not be big
* Each function implement only `one` feature
* Avoid `duplicated` code
* Giving `instruction` or `explanation` in code
* Provide `meaningful` name (variables, classes, functions)

## Maintainability

* Comments should give the `intelligible` explanation (remove useless comments)
* Perform `unit testing`
* Provide `doctoring` in each places
* Run code `analysis tool` (e.g. Pylint, flake8, etc..)

## Accuracy

* Any loops should be `terminated`
* Validating files, data, fields
* Delete `unnecessary` objects
* Indexes within bounds

## Reliability and Robustness

* Well-defined unit test
* Test should cover `all cases` (e.g. normal cases, border cases, edge cases, extreme cases, error cases, impossible cases, etc...)
* Implement `continuous integration` (e.g. Travis-CI)

## Security

* Avoid exposing `sensitive data` and classes
* Limited `approachability` of methods, classes, fields, and interfaces

