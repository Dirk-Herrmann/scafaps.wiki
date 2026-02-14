# Scafaps: Static Code Analysis False Positives Suppression

scafaps is a small set of tools that support a different approach to suppress false positives from static code analysis tools.  If you need a bit more background on this to understand what scafaps is for, I encourage you to read the [motivation](https://github.com/Dirk-Herrmann/scafaps/wiki/Motivation) page.

Scafaps shall make it possible for you to live with remaining false positives from static code analysis.  That is, you shall not feel the need to take awkward measures to get rid of those warnings: No need to "fix" code that does not need fixing, no need to add cryptic suppression comments to your code, etc.


# The scafaps approach

## Workflow

The scafaps workflow is simple:

1. You take your code (call this your version #1), run static code analysis (with a plausible configuration) and fix what is worth fixing - but not more.  This results in your code version #2.  When running static code analysis over your code version #2 there will be some remaining warnings - those that you have decided not to fix.

2. You store the output of the static code analysis for your code version #2 as a reference.  (In fact, you modify it a bit, but we come to that later.)  The reference will still contain the warnings which you have not fixed and which you have classified as false positives.  You don't want to see these warnings any more during future runs of the static code analysis.

3. Whenever you make further changes to your code (resulting in versions #3, #4 etc.), you run the static code analysis again.  The output of these runs of the static code analysis are compared (with the help of scafaps) against your stored reference.  Scafaps will suppress the warnings from the reference _and will only show differences that pop up due to your changes_.

4. Sometimes you will have to update your reference as well, to incorporate new false positives, or delete some which do not appear any more because the respective code has been deleted.


## How to prepare the reference

In a way, scafaps is not much more than a diff.  You compare the old static code analysis output against the new one.  But, if it was really just a diff, the following problems would lead to annoyance:

* The static code analysis output contains line and column numbers to indicate where the code is located that causes the warning.  Thus, if you add or delete lines before the code that causes the warning, the line number in the sca output will change.  Then, the diff will show differences, although they are not relevant for you.

* Similarly, indentation may change (or whitespace in general), typos in comments may be fixed, string contents may be changed etc.  Since many sca tools print the offending code, all these changes would lead to differences which may not be relevant for the diff.

Therefore, the reference is not stored as the plain output of the sca run.  Instead, the output is taken, converted into regular expressions, and then stored.  Line numbers are converted into regular expressions for line numbers.  Strings are converted into regular expressions for arbitrary character sequences enclosed in quotes.  Comments are converted into regular expressions for arbitrary character sequences enclosed between, say, "/\*" and "\*/" (for C, C++, Java etc.).

The reference is, summarized, not lines of plain text to _compare_ against, but lines of regular expressions to _match_ against.


## What scafaps really does

What scafaps really does is to perform something like a diff, but more general.  A diff shows if two lines are not _equal_.  Scafaps, however, shows if the regexp from the reference and the line from the new run of the static code analysis tool do not _match_.  Both diff and scafaps try finding a small set of differences.


# How to use it

You run the static code analysis tool and store the output.  Simplified, you do the following:

`bash> sca-tool my-code.c > my-code.c.suppress.tmp`

The file `my-code.c.suppress.tmp` is the initial version of the reference.  As of now, the reference is just the exact output of the static code analysis tool.  You now can manually edit the reference file, or you can use the small helper tool `regexpify.sh` that is part of scafaps.

The tool `regexpify.sh` reads lines from stdin and prints them as regular expressions to stdout.  You have some control about what kind of conversions `regexpify.sh` performs.  You can decide that it converts concrete numbers (like, `42`) into regular expressions for numbers (like, `[0-9]+`).  This way, the reference gets robust against line number changes - but beware, other numbers, like constants in the code, are also transformed.  Or, you can decide that it converts some concrete white space at the beginning of a line into a regular expression for white space.  This makes the reference robust against indentation changes:

`bash> regexpify.sh --indent --nums < my-code.c.suppress.tmp > my-code.c.suppress`

But, even after processing with `regexpify.sh` you may still want to edit `my-code.c.suppress`, because there will likely be more possibilities to make things more abstract.  The final version of `my-code.c.suppress` should be put under version control.  You can store the reference files wherever you like, possibly in a dedicated directory tree.

For a properly written reference file `my-code.c.suppress`, the following run of your sca-tool should show basically no output (except for a short summary from scafaps) - at least if you have not made any modifications to your code:

`bash> sca-tool my-code.c | scafaps.py my-code.c.suppress`

But, even in case of modifications of your code, you may still not see further output - if no additional warnings appear, if no warnings disappear, if the order of warnings stays etc.  Otherwise, you will see some diff-like output from scafaps.  This output has the following structure:

* Lines starting with `+` indicate that there is something additional in the output of the static code analysis tool.
* Lines starting with `-` indicate that there is some part of the reference for which there was no counterpart in the output of the static code analysis tool.

And, that's basically it.  More information can be found by calling the tools `regexpify.sh` and `scafaps.py` with `-h` or `--help`.


# Features

## Comment lines

Lines in the reference file that start with a `#` are comment lines.  This allows you to give an explanation why you want to suppress certain warnings.  In most cases it is certainly better if it is apparent from the source code why a certain construct is intentionally used.  There are, however, cases where some commenting is helpful in the reference file.  One such scenario is when the static code analysis is buggy and creates warnings about constructs that simply are not present in the code.

To match against output lines from the static code analysis that start with `#`, like `# some source code comment`, you can create a matching regexp simply by putting the `#` between square brackets, like `[#] some source code comment`.  The tool `regexpify.sh` will do this automatically for you.


## Suppression files as executables

Since lines in the reference file that start with `#` are comments, you can make your reference file an executable by setting the execute permission on the file and adding a shebang line to the top:

`#!/usr/bin/env scafaps.py`


## Context, coloring etc.

Scafaps itself does not have any dedicated options for adding context lines or coloring the output.  There are, however, some tricks that can be used to achieve that effect.  See section 'Tips and tricks' below.


# Hints

## Don't overuse suppression

It is best to consider scafaps as a last resort to get rid of messages.  The following approaches should be used first:

* Configure your SCA tools to deactivate checks that make no sense in your context.  Some tools provide advanced configuration options that allow to deactivate specific checks under defined circumstances.  For example, C/C++ checks could be deactivated for system header files or external header files in general, or checks can be deactivated when occurring in a macro context etc.
* Analyze the SCA warnings and fix your code where this is appropriate.

This way the number of remaining false positives should already be fairly small - hopefully even zero for many files.


## More complex SCA environments

In practice you could have

* several static code analysis tools in use
* maybe the same tool in different versions
* different configurations in which you run the tools

This can be handled by storing different reference files.  You can use some naming convention for the file names, like:

`<original-file-name>.<tool-name>.<tool-version>.<tool-config>.suppress`

For example, `my-app.cpp.clang-tidy.16-0.full-config.suppress`.  While this is in principle possible, you will have to define an approach for yourself where things don't get out of hand.  Scafaps is just a tool - whether you use the hammer to hit the nail or your thumb is up to you.


## No need for dummy suppressions files

As described above, ideally you would not even have any remaining false positives for many files.  When automating your static code analyses, you would, however, want to have a uniform integration of scafaps.

To keep you from having to add dummy suppressions files just to have a suppression file matching every source file, scafaps offers the `--suppressions-file-not-found` option, which allows you to define the behavior for the case that the suppressions file can not be found.  The choices for `--suppressions-file-not-found` are `error` (the default), `empty` and `pass`.  When choosing `empty`, Scafaps will handle a non-existing suppressions file as an empty suppressions file.  When choosing `pass`, in case of a non-existing suppressions file scafaps will simply copy the input to the output.


# Tips and tricks

## Showing also lines that were matched successfully

With verbosity level 1, that is, giving command line option `-v` or `--version` once, scafaps will not only show the differences between the suppressions file and the input, but also the line pairs that match.  The line from the suppressions file is prefixed with '~', and the line from the input file is prefixed with '='.

With the help of `grep` you can make this output more convenient for you.  By piping the `scafaps -v ...` output through `grep -v '^[~]'`, you only get the lines starting with `+`, `-`and `=`, that is, the matched input lines and the differences.  Alternatively, by piping the `scafaps -v ...` output through `grep -v '^[=]'` you get the matched suppression lines and the differences.


## Differences with context and colors

Using the `-v` option as described above gives you all matches and differences, discriminated in the output by the first character in each line.  Again, with the help of `grep` you can turn this into an output that shows the differences with some context lines and coloring:

`bash> sca-tool my-code.c | scafaps.py --verbose my-code.c.suppress | grep -v '^[~]' | grep -C 3 '^[-+].*'`

The first `grep` command filters out the suppression lines from the pairs of matching lines.  The second `grep` filters out the lines indicating differences (and colors them according to grep's coloring scheme), plus ensures that there is a context of three lines before and after each section of differences.

An even more sophisticated solution is the following:

```
sca-tool my-code.c | 
   scafaps.py --verbose my-code.c.suppress | # use --verbose to show all matching line pairs
   grep -v '^[~]'                          | # from the matching line pairs drop the regexps
   grep -B 5 -A 2 '^[-+]'                  | # pick the mismatches with some context before and after
   GREP_COLORS='ms=01;31' grep -E --color=always '^[+].*|$' | # color unmatched sca lines in red, and, ...
   GREP_COLORS='ms=01;32' grep -E --color=always '^[-].*|$'   # ... unmatched suppression lines in green
