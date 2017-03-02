This page describes a rough Roadmap for the future of ALE, with milestones and ideas for the vague future. Ideas on this page should be considered roughly the direction ALE is heading in.

---

## Version 1.2

_[Click here](https://github.com/w0rp/ale/milestones/Version%201.2) to view Issues and PRs in this milestone._

### Supporting running some linters only with files on disk

#### Rationale

ALE is primarily designed to run linters to check the contents of Vim buffers, instead of files on disk. This allows the plugin to check for errors or warnings before a file has been saved, which is a key advantage especially for users who write code in simpler scripting languages, in web languages, etc.

The goal for linter integrations in ALE should generally be to push as hard as possible to make it so Vim buffers can be checked without having to first save any changes back to a disk. Achieving this goal is however sometimes exceedingly difficult to the point of absurdity, or outright impossible, for some linter integrations. Thus, ALE should offer some support for running a subset of linters only against files on disk.

#### Requirements

1. When some linters for a filetype only run against files on disk, it should be possible for other active linters to still check for problems while editing the file.
1. Errors and warnings which are set for linters which run only against files on disk should not be erased when linters which run as the files are modified are run.
1. Signs for linters which only run against files on disk should not be cleared when linters which run against buffers are run.
1. Highlights for linters which only run against files on disk should not be cleared when linters which run against buffers are run.
1. The echo messages should somehow be updated to reflect the correct line and column numbers for linters previously run against the file on disk as a line is modified. (Say if a line is deleted, etc.)
1. The loclist and quickfix items for linters run against files on disk should be preserved when linters run against only the buffer are run.
1. When linting is performed against a file on disk, the linters which use the buffer should also be run again, in tandem.

---

## Ideas for the future

_Ideas will be added here later..._

## Ideas considered, but abandoned

### Co-operation with other linter plugins

#### Rationale

Vim plugin linting tools are typically designed to be the sole linting plugin installed. Some older linting tools may not have some of the more modern features which ALE offers, but they probably instead offer a much wider variety of linter integrations. It would be advantageous for ALE to be tweaked so it can run alongside existing linting tools, if at all possible. Then ALE could be used for running its best linters, while other existing linter integrations in older tools could be used until ALE is capable of replacing them to some level of satisfaction.

#### Conclusions

While it would be nice to co-operate with other linter plugins, doing so in practice is either impossible or so difficult the efforts to implement such a feature would consume all available development time. If ALE development is focused solely on working with existing plugins, development will stagnate, and no real progress will ever be made for ALE. For these reasons, ALE will never co-operate with other linter programs. Users must choose between ALE or another plugin.

Some warning messages may be added to ALE in future. It would be useful for the plugin to inform users that because another linter plugin is currently installed, that ALE might not work properly. Some mechanism could be offered for disabling these warnings, probably with a simple global variable.