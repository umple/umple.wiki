Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## 2018-04-23
Added handling for error 29 (incompatible types compared in constraint).

## 2018-04-17
Added handling for error 28 (constraint on undefined variable name).

## 2018-04-10
Finalized homebrew formula.

## 2018-04-04
Got formula to install files to keg and create a symlink on user's path. Once 1.27.1 is released, I will make the final updates to the formula to use the new version.

## 2018-04-03
Fixed issue with connectivity, it was caused by the URL specified in the release 1.27.0 tar to only specify the domain, but not the specific webpage (http://cruise.eecs.uottawa.ca instead of http://cruise.eecs.uottawa.ca/index.shtml).

## 2018-04-02
Found Issue with Homebrew build. Ant checks for internet connectivity to repo1.maven.org, cruise.eecs.uottawa.ca, and github.com, (and fails if it cannot connect), but the second host cannot be resolved from the terminal.

## 2018-03-28
Got Homebrew to succesfully build umple. Still need to create a keg and copy in required files.

## 2018-03-27
Looked into changes necessary to ant build for Homebrew.

## 2018-03-21
Continued investigated Homebrew formula. Currently focussing on getting a separate Homebrew tap set up.

## 2018-03-14
Continued investigated Homebrew formula. Currently getting error "Can not resolve dependencies without Internet connection." when building through Homebrew.

## 2018-03-10
Started investigating creating a Homebrew formula for Umple.

## 2018-03-05
Further investigated way to implement errors [28](http://cruise.eecs.uottawa.ca/umple/E028ConstraintIdentifierIncorrect.html) and [29](http://cruise.eecs.uottawa.ca/umple/E029ConstraintTypeMismatch.html) for issue [1164](https://github.com/umple/umple/issues/1164).

## 2018-02-27
Continued work on issue [1164](https://github.com/umple/umple/issues/1164). Began looking for way to implement errors [28](http://cruise.eecs.uottawa.ca/umple/E028ConstraintIdentifierIncorrect.html) and [29](http://cruise.eecs.uottawa.ca/umple/E029ConstraintTypeMismatch.html).

## 2018-02-19
Continued work on issue [1164](https://github.com/umple/umple/issues/1164) and created pull request. Fixed additional issue with const attributes being treated as regular variables (with "aVar" or "getVar()", instead of "var").

## 2018-02-18
Continued work on issue [1164](https://github.com/umple/umple/issues/1164). Finished tests. Reimplemented displaying of constraints to be uniform across all languages.

## 2018-02-14
Continued work on issue [1164](https://github.com/umple/umple/issues/1164). Implemented tests. Discovered that previously implemented method of displaying constraint only works for java.

## 2018-02-08
Continued work on issue [1164](https://github.com/umple/umple/issues/1164). Error messages now display constraint that was violated instead of just the variable name. Discovered new issue where errors 28 and 29 are not getting thrown.

## 2018-01-28
Continued work on issue [1164](https://github.com/umple/umple/issues/1164). Multiple constraints on a single variable are now all represented in the setter instead of just the last one, and all constraints over multiple variables show up in the constructor.

## 2018-01-28
Continued work on issue [1164](https://github.com/umple/umple/issues/1164).

## 2018-01-27
Started work on issue [1164](https://github.com/umple/umple/issues/1164).

## 2018-01-21
Addressed issue [1181](https://github.com/umple/umple/issues/1181) and created pull request [1205](https://github.com/umple/umple/pull/1205).

## 2018-01-20
Finished work on issue [1159](https://github.com/umple/umple/issues/1159) and created pull request [1201](https://github.com/umple/umple/pull/1201).

## 2018-01-19
Continued work on issue [1159](https://github.com/umple/umple/issues/1159).

## 2018-01-13
Started work on issue [1159](https://github.com/umple/umple/issues/1159).

## 2018-01-08
Did initial build of Umple.