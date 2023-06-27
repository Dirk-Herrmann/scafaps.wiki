# Scafaps: Static Code Analysis False Positives Suppression

## Background

### Static Code Analysis

Static Code Analysis (SCA) is one of the techniques that are applied to detect potential problems in software code.  In contrast to dynamic analysis techniques, during SCA the software is not executed.  With SCA, potential problems are identified on source code level by some means of formal analysis of the code.  SCA is typically performed with the help of dedicated tools.  As result of their analysis, the tools report a list of "warnings".

For many programming languages, different SCA tools are available.  The different tools vary with respect to which potential problems they are aiming to find, and how precise their respective analysis is: Some problems can only be found with one tool or a small set of tools, while there are also problems that are found by practically every tool.  However, there is no single tool that is capable of finding all potential problems with the maximum level of preciseness.  It is therefore generally recommended to use a set of tools such that a larger set of problems can be found.

Note that, since most compilers and interpreters are also capable of identifying and reporting certain problems in the code, they also classify as static code analysis tools in this respect.


### False Positives

One fundamental problem of static code analysis is, that among the warnings that are reported are "false positives".  The term false positive in the context of scafaps indicates the following situation: An SCA tool issues a warning about a piece of source code, but the developers take the informed decision that the source code is good as it is.


#### Reasons

There are several reasons why false positives can occur:

* The analysis of the SCA tool may be just buggy.  For example, the tool claims to have identified some suspicious construct in the code, but the code does not contain that construct.  Such bugs are surprisingly often in SCA tools.
* The depth of analysis can be insufficient.  For example, a tool might report a potential arithmetic overflow for some expression in the code, although it can be seen from the surrounding code that the values that can occur will never lead to an overflow.
* Some code constructs are suspicious but still have valid uses.  For example, in C++, constructors with just one argument should typically be marked with the keyword `explicit`.  Some SCA tools will therefore report the lack of the keyword `explicit`, because it is likely an omission.  It can, nevertheless, depending on the semantics of the types involved, be a valid design decision _not_ to mark the constructor as `explicit`.  The SCA tools, however, can not distinguish these cases.
* Some improvements are only relevant for parts of the code.  For example, performance improvements may be less relevant for test code than for production code.  Portability improvements may be irrelevant for hardware driver code etc.
* Certain warnings are about coding style.  For many programming languages there exist several popular coding styles, and choosing one means the code will fail the checks for the adherence to the others.
* Sometimes the risk of changing the code can be considered too high.  For example, if the warning indicates a piece of code that could be changed to improve readability, changing the code might result in a bug.


#### Problems

The occurrence of false positives is a problem because of the following reasons:

* False positives require some effort to be identified as such.
* If the amount of false positives gets too high, the true positives can get lost in the shuffle: After reviewing twenty times a warning and identifying it each time as a false positive, chances are that the review of the twenty-first is not any more done thoroughly.
* Developers can feel obliged to change their code just to get rid of the warning.  This can result in code that is worse than before.
* The ratio of false positives increases over time: After the first round of SCA, when the true positives have been fixed but the code related to the false positives has not been touched, the false positives will still be reported in subsequent rounds of SCA.


### Suppression Techniques

