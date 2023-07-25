# Original Idea

The original idea that was the starting point for the work on scafaps was the following: Store the output of a previous SCA run, which only contains the false positives and `diff` it against the next run.

The problem with this very simple approach is, that the diff will show lots of irrelevant differences.  The output of a newer SCA run may differ from the previous one even if only changes occur in:
* file paths (like, user's home directory)
* line or column numbers
* Changed indentation, white space
* Comments, string contents

# Improvement of the Original Idea

To avoid the aforementioned problems, the idea to use a simple diff was extended such that the suppression file is not compared verbatim, but contains regular expressions.  With regular expressions, irrelevant changes can be filtered out.  If the amount of white space is irrelevant, then instead of an exact amount of blanks, simply the regular expression ` *` is used.  In short, the basic idea for scafaps is the following:

The suppression file contains lines, each of which contains a regexp.

The output lines are matched against the regexp lines.

The matching uses an algorithm similar to diff, but where diff checks for equality, scafaps checks for match.

See [Longest Common Subsequence](https://en.wikipedia.org/wiki/Longest_common_subsequence) for a basic diff algorithm, and [Hunt-Szymanski-Algorithm](https://en.wikipedia.org/wiki/Hunt%E2%80%93Szymanski_algorithm) for an optimization, and [the paper from Hunt and Szymanski](https://cse.hkust.edu.hk/mjg_lib/bibs/DPSu/DPSu.Files/HuSz77.pdf) with their description of the algorithm.


# Extensions:

ACCEPTED: The suppression file can contain comment lines.  This can be helpful to explain why a certain output is expected and classified as false positive.  Obviously, this would in many cases be made explicit within the source code itself, but there could be reasons to also mention this in the suppression file.

ACCEPTED: The suppression file can contain pre-defined regexps to simplify the creation of the regexp and also make it more readable.  For example, `%path%` could be used in the suppression file and automatically replaced by `(/[a-zA-Z0-9_-]*)*/` or some better regexp.  Possibly the set of %\<name>% tags could even be defined by the user.  Candidates for pre-defined names are `%path%`, `%indent%`, `%comment%`, `%string%`, `%number%`, `%full-line%`, ...  If actually the sequence `%path%` shall be matched, then this can easily be achieved by quoting the `%`, as `%path\%`.

REJECTED: The suppression file can contain a shebang line.  This would allow to treat the suppression file as an executable, starting scafaps as the interpreter of the suppression file.  As of now it is not apparent in which circumstances this feature would be helpful.

REJECTED: The suppression file contains clusters of lines which must match together.  That is, a match is only a match if all lines of the cluster match.  This could be used to ensure that consecutive input lines belonging to the same warning will be treated as an entity.  But, it is questionable if this feature is worth the extra effort: The primary goal of scafaps is to identify relevant changes between runs of the SCA.  This feature does not seem to contribute in a significant way.As long as these changes are shown and as long as irrelevant changes can be sufficiently well suppressed.

Each output line is regexpified for the comparison - which can then be done an equality check.
   When output, however, the original line is shown with line numbers etc.

For different SCA tools, different regexpifier frontends exist.

There can be "generic" matches which are filtered out before
   like, general suppressions of warnings in defined contexts

The may be some special handling of "position marker lines", like "     ^"

The following can be regexpified to become more generic
* file paths up to the point where the directory and file name become relevant.
* line-numbers converted into [0-9]+
* indentation converted into $[ ]*
* comments