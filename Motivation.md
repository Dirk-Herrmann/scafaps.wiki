# State of the Art

This section describes some aspects of the state of the art with respect to static code analysis that have been my motivation to start the scafaps project.

## Static Code Analysis

Static Code Analysis (SCA) is one of the techniques that are applied to detect potential problems in software code.  In contrast to dynamic analysis techniques, during SCA the software is not executed.  With SCA, potential problems are identified on source code level by some means of formal analysis of the code.  SCA is typically performed with the help of dedicated tools.  These tools usually perform a number of different checks on the source code, and, as the result of their analysis, the tools report a list of "warnings".

Many of the checks intend to identify functional problems in the code, but there can also be checks to identify non-functional problems, like, code constructs that limit portability, have bad performance or make the code less readable.  There will likely be some checks that look for typical omissions in the code, but also checks that identify code constructs which indicate that the author of the code likely misunderstood subtle aspects of the programming language.

For many programming languages, different SCA tools are available.  The different tools vary with respect to which potential problems they are aiming to find, and how precise their respective analysis is: Some problems can only be found with one tool or a small set of tools, while there are also problems that are found by practically every tool.  However, there is no single tool that is capable of finding all potential problems with the maximum level of precision.  It is therefore generally recommended to use a set of tools such that a larger set of problems can be found.

Note that, since most compilers and interpreters are also capable of identifying and reporting certain problems in the code (by issuing the so-called compiler-warnings), they also classify as static code analysis tools in this respect.


## False Positives

One fundamental problem of static code analysis is that among the warnings that are reported are "false positives".  The term false positive in the context of scafaps indicates the following situation: An SCA tool issues a warning about a piece of source code, but the developers take the informed decision that the source code shall be left as it is.


### Reasons

There are several reasons why false positives can occur:

* The analysis of the SCA tool may be just buggy.  For example, the tool claims to have identified some suspicious construct in the code, but the code does not contain that construct.  Such bugs are surprisingly often in SCA tools.
* The depth of analysis can be insufficient.  For example, a tool might report a potential arithmetic overflow for some expression in the code, although it can be seen from the surrounding code that the values that can actually occur at run-time will never lead to an overflow.
* Some code constructs are suspicious but still have valid uses.  For example, in C++, constructors with just one argument should typically be marked with the keyword `explicit`.  Some SCA tools will therefore report the lack of the keyword `explicit`, because it is likely an omission.  It can, nevertheless, depending on the semantics of the types involved, be a valid design decision _not_ to mark the constructor as `explicit`.  The SCA tools, however, can not distinguish whether the keyword `explicit` was forgotten or left out by design.
* Some improvements suggested by SCA tools are only relevant for parts of the code.  For example, performance improvements may be less relevant for test code than for production code.  Portability improvements may be irrelevant for code of a hardware driver etc.
* Certain warnings are about coding style or conventional aspects.  For many programming languages there exist several popular coding styles, and choosing one style means the code will fail the checks for the adherence to the other styles.
* Some industry coding standards come with rule sets that contain rules which appear to be defined on purely hypothetical basis.  See for example two independent studies on the effectiveness of some [MISRA-C](https://en.wikipedia.org/wiki/MISRA_C#Criticism) rules.
* Sometimes the risk of changing the code can be considered too high.  For example, some warnings indicate code constructs that could be changed to improve readability - however, applying changes always bears the risk to introduce a bug.  Thus is can be decided that the respective change will not (yet) be applied, but rather in a later, less critical project phase.
* The code to which the warning refers is not subject to changes.  This can happen in case of third party code which has to be part of the analysis.  Another scenario is generated code.


### Problems

The occurrence of false positives is a problem because of the following reasons:

* Each false positive requires some effort to be identified as such.
* If the amount of false positives gets too high, the true positives can get lost in the shuffle: After reviewing twenty times a warning and identifying it each time as a false positive, chances are that the review of the twenty-first is not done very thoroughly any more.
* The ratio of false positives increases over time: After the first round of SCA, when the true positives have been fixed but the code related to the false positives has not been touched, the false positives will still be reported in subsequent rounds of SCA.
* Developers can feel obliged to change their code just to get rid of the warning.  This can result in code that is worse than before.  Unfortunately, this is a very common behavior:
  * partly because some developers trust the SCA tools blindly,
  * partly because developers want to get rid of warnings also because of the aforementioned problems with false positives,
  * partly because some organizations put pressure on teams based on the number of warnings issued by the SCA tools.


## Suppression Techniques

Since false positives are known to have the aforementioned problems, most tools provide means to inhibit the issuing of selected warnings in specific circumstances:


### Tool Configuration

The output of warnings that refer to certain source files can be suppressed in a tool's configuration.  This allows to have system files or third party files included in the analysis (which can even be necessary for the analysis to be performed), but without getting warnings for these files: these warnings would typically not be helpful anyway, because system or third party files usually cannot be fixed.

Certain checks and the resulting warnings can be completely disabled in a tool's configuration.  This is a plausible approach if some warnings do not appear to be helpful at all, for example if the warning is about stylistic or conventional aspects, and the code follows a different style / convention.  With a bit of effort it is possible to use such a feature in a way that different configurations can be used for different source files.  Then, different architectural parts can be handled differently, test code can be handled specially etc.

Some tools have fairly sophisticated configuration possibilities which can suppress warnings under specific circumstances, for example when occurring in combination with certain symbols, macros, standard library functions etc.


### Special Syntax

Some tools provide means to write code in a slightly modified way, which is meant as an indication by the developer that the respective code construct is used intentionally.  For example, some tools accept a comment `/* fallthrough */` in C or C++ code as indication for an intentional omission of a `break` statement between two `switch` clauses.  Or, by adding another pair of parentheses, an assignment in an `if` condition can be marked as intentional: `if ((x = y + 1)) ...`.

One problem is that these forms are not standardized.  However, the languages have evolved over time such that more such hints can be given in a standardized form.  Examples in C++ are the addition of the `override` keyword, various attributes like `[[fallthrough]]`, `[[noreturn]]`, etc.


### Separate Classification Storage

At least one tool I am aware of stores the warnings together with some information about the related code in a central data base.  The result of the evaluation of the warnings by the developers is then added as extra information to the data base.  Warnings marked as false positives in the data base will then not be presented to the developers in subsequent analysis runs.  In fact, the information about the warnings in the data base is represented in a form that allows the tool to keep track of certain kinds of changes to the source code.  Like, if due to some additions to the code the lines of a warning change, the tool is still capable to identify the warning at its new position as the same warning and therefore also honor any previous decisions about it status as false positive.


### Suppression Comments

Many tools allow to add specific comments to the code to suppress the output of specific warnings.  The following examples show possibilities to suppress warnings on single lines:
* Clang-Tidy
  ```lang-c
  Foo(double param); // NOLINT(google-explicit-constructor, google-runtime-int)
  ```
* PC-Lint
  ```lang-c
  foo(bar); //lint !e123
  ```

There are also possibilities to disable warnings for whole regions of code.  This can be useful if a certain construct is used by design frequently in some area of code.  It can even be necessary if there are warnings that are not related to a single line, but, for example, to a whole function or class.
* Clang-Tidy
  ```lang-c
  // NOLINTBEGIN(*-avoid-c-arrays)
  int array[10];
  // NOLINTEND(*-avoid-c-arrays)
  ```
* PC-Lint
  ```lang-c
  /*lint -save -e123 */
  foo(bar);
  /*lint -restore */ 
  ```

The possibilities to describe suppressions in comments can be similarly sophisticated as they can be for the tool configurations.


## Problems with Suppression Comments

The possibility to suppress specific warnings directly at the location in the code that is causing them seems like a perfect solution to the problem.  It is easy to do - changing configuration files or SCA tool command line options can be more difficult.  It is also a very precise way of suppressing a specific warning at a specific location in the code.  It may even be the only way to do such a specific suppression: On the command line or in the configuration file, suppressions will likely have to be more general, like, completely deactivating a whole check, or deactivating a check in a whole file or the like.

Because of these advantages, the possibility to silence false positive warnings by adding suppression comments is very frequently used by developers when applying SCA to their code.

Despite the aforementioned benefits, there are unfortunately also some severe drawbacks of adding suppression comments to the source code:
* The comments add clutter to the code.  This would be bad enough even if the comments would provide some useful information to a human reader.  But, as the examples show, the suppression comments are often not human readable at all.  The problem gets worse when more checks of the SCA tools are activated.  Often a single line of code is addressed by several SCA warnings.  There are examples for code pieces where the amount of suppression comments severely reduces the code's readability.  My impression is that there is also more hesitation to perform refactoring on code with lots of suppression comments...
* This problem gets worse if several SCA tools are used, because the suppression comments have to be added for each tool separately, as there is no standard for suppression comments.  Adding a new tool to a team's process or switching between tools gets more difficult each time.  Dropping a tool and cleaning the code from the suppression warnings of the dismissed tool is a horror.
* Once in the code, the comments tend to stay untouched.  This is also because they do not convey their meaning to the developers, who can not easily maintain them together with the associated code.  As a consequence, the comments can get outdated:
  * Possibly the code construct that caused the warning has disappeared due to a code change.
  * The tool configuration may have changed such that the respective check is no longer active.
  * The code may have changed such that now the false positive has become a true positive.  This is the worst situation, because despite of the fact that the SCA tool could in principle detect the problem, no warning will be shown due to the suppression comment.  Moreover, this can even fool a human reviewer who detects the problem, but sees that specific suppression comment and assumes the author of the code already was aware of the problem.

Particularly that last scenario with the suppressed true positive warning due to the outdated suppression comment makes it clear that, in case of changes to the code, existing suppression comments should be revoked and the code should be checked again.  Sad to say, I have never seen this happen in practice.


## Conclusion

While static code analysis is an extremely helpful quality improvement activity, the handling of false positives is still a problem.  Particularly the tendency to have more and more suppression comments added to the code is a severe drawback: SCA should have the effect that the quality of the code improves - but one important quality dimension, i.e. readability, can actually suffer.

Therefore, scafaps aims at providing a different and hopefully better approach to handling false positives.


# Objectives

## Main Objective

The main objective of scafaps is, to make it unnecessary to clutter the source code with suppression comments of the various SCA tools.  The general assumption is, that all the other possibilities of the SCA tools to eliminate false positives are exploited, like, tool configuration files, command line options etc.  Scafaps can then be used to handle the remaining false positives.

The basic idea of scafaps is to maintain some additional information aside of the actual code.  For example, for some source code file `F`, analyzed with tool `T` in configuration `C`, there could be a file `F.T.C.suppress`.  Then, the output of the analysis of `F` with SCA tool `T` with configuration `C` would be passed through scafaps, where scafaps would get `F.T.C.suppress` as suppression information.  Scafaps would filter out all warnings that are listed in `F.T.C.suppress`, such that only additional or modified warnings would remain.


## Detailed Objectives

### Filtering of known false positives

From textual output of static analysis tools, known and configured false positive warnings shall be filtered out.


### Changes in the set of warnings

Newly occurring warnings (e.g. because of code changes, changes of the SCA tool configuration, SCA tool updates) for which no suppression is configured shall not be filtered out.

Certain irrelevant modifications, like, insertion or deletion of lines before some piece of code with the false positive warning, shall be handled gracefully such that the suppression still works.

Relevant modifications, like, changes within an arithmetic expression, shall result in the respective suppression to fail, that is, such a warning shall not be filtered out.

TBC: For the case that a warning disappears from the SCA tool output... (to be defined)


### Different tools and configurations

Different static analysis tools shall be supported, given that they produce textual output.  Ideally, the tools produce deterministic output.  Whether also non-deterministic output can occur in practice and can then be supported will be analysed along the way.

Users shall be able to apply the same SCA tool on the same code with different configurations:
* High frequent, fully automated analyses to be run on every code change, performed with a selection of relevant checks.
* Low frequent analysis with additional warnings, also used to fine tune the selection of warnings for all scenarios.
* Need base analysis with many warnings, e.g. when hunting a hard-to-find bug - in such a case developers may want to run an analysis that shows _all_ potential problems, even ones that have been analyzed and excluded as not relevant before.
* Analysis for management risk reports only performing checks that can indicate potential functional problems, and therefore leave out warnings aiming at improved readability, maintainability etc.


### Workflow

It shall be easy to maintain the configuration files (removing, adding, updating suppressions)
* scafaps shall provide location information whenever some suppression fails
* scafaps shall support in the creation of configuration files from actual SCA tool output

It shall be possible to add explanations to the suppressions in the configuration files