# Simple idea:

The suppression file contains lines, each of which contains a regexp.

The output lines are matched against the regexp lines.

The matching uses an algorithm similar to diff.
  See [Longest Common Subsequence](https://en.wikipedia.org/wiki/Longest_common_subsequence) for a basic algorithm,
  and [Hunt-Szymanski-Algorithm](https://en.wikipedia.org/wiki/Hunt%E2%80%93Szymanski_algorithm) for an optimization,
  and [the paper from Hunt and Szymanski](https://cse.hkust.edu.hk/mjg_lib/bibs/DPSu/DPSu.Files/HuSz77.pdf) with their description of the algorithm.


# Extensions:

The suppression file can contain comment lines

The suppression file can contain a shebang line

The suppression file contains clusters of lines which must match together
   That is, a match is only a match if all lines of the cluster match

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