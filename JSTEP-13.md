Back to [JSTEP](JSTEP) page)

# Long-Term Support (LTS) branches, versions

## Author

Tatu Saloranta (@cowtowncoder)

## Version history

* 2025-04-22: Create first proposal

## Status

Initial discussions.

## Current Approach (Jackson 2.x)

When releasing official "dot-oh" minor version like `2.18.0`, we create a new branch for the next minor version development: `2.19`. Older branches are supported in "train" style: last N minor versions are kept officially open.
"Open" means that:

1. Some bug fixes are back-ported into older Open versions: which ones get merged and where is on case-by-case basis.
2. Patch releases are made from older Open versions loosely based on accumulation of fixes (but sometimes based on criticality of specific fix(es)).
3. All fixes are merged forward from the oldest backport -- so if, for example, if we are working on `2.19` pre-2.19.0, and have 2.16, 2.17 and 2.18 open, we might backport a simple/safe fix to 2.17, merge forward into 2.18 and 2.19. This is done by either fixing in the oldest target branch or cherry-picking from current to target. Expected ease of merging and relatively risk are used to decide which of the open branches is the target branch.

Formerly open branches are closed in FIFO order: the oldest open branch is always closed first. Closing of a branch is usually due to release of a new "dot-oh" minor version -- so, for example, since at this point 2.16 is the oldest open branch, when 2.19.0 is released, 2.16 branch will likely be closed (2.17 might be too, or might be not).

List of open branches can be found here: https://github.com/FasterXML/jackson/wiki/Jackson-Releases

## Challenges for users



## Proposed change




