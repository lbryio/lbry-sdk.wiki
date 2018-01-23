## Overview

We're doing Scrum-lite. Sprints start on Monday.

_All times are US/Eastern_

## Sprint Board

The sprint board is [here](https://github.com/lbryio/lbry#boards). Install the [Zenhub extension](https://chrome.google.com/webstore/detail/zenhub-for-github/ogcgkffhplmphkaahpmffcafajaocjbd) if you can't see it.

Protocol team standups are at 10am, app team standups are at 11am.

## Story Points

- `1` - half a day
- `2` - a day
- `5` - several days
- `10` - a week
- `20` - two or more weeks

## Definition of "Ready for Work"

- has a title
- has a [user story](https://en.wikipedia.org/wiki/User_story#Common_templates)
- has a time/complexity estimate
- team agrees they understand what is to be done
- team agrees item is ready


## Definition of "Done"

- required work is done
- tests for new work are written and pass
- unit/functional/integration/regression tests pass
- finished work was tested manually
- its secure
- documentation is written/updated
- code is merged into master
- code is ready to go live
- team agrees item is done

## Dev Process

1. assign issue to yourself, mark it as In Progress
1. code code code commit code test code commit test feedback code test ...
   1. n.b - a WIP pull request can be created here to solicit feedback
1. squash/rebase code for sharing, write quality commit messages
1. run automated linting/testing suite. if there are issues, goto 1
1. test the code yourself (on every OS/platform/environment we support)
1. document your changes in the [changelog](https://github.com/lbryio/lbry/wiki/Changelog-format)
1. create PR (or update existing PR)
1. assign someone to review and approve your PR. if reviewer raises any issues, goto 1
1. squash fixup commits; merge your PR into master; delete branch
1. close issue

## Code Standards

0. [the maxims](https://gist.github.com/lyoshenka/0a43205aa9a072b196ff87e2c689a8b9)
1. Every commit in master should work and pass tests/linting 
2. See [Branching and Merging](https://github.com/lbryio/lbry/wiki/Branching-and-Merging) for how to git
3. Commit messages should be informative, aimed at developers, and provide context/explanation for the change being made
4. Commits on master should stand-alone
5. Force pushes on feature branches are allowed; please commit early and often, but clean-up the mess before merging into master.
6. Pull requests should have an informative changelog entry (see [changelog format](https://github.com/lbryio/lbry/wiki/Changelog-format)). The changelog is aimed at downstream developers and technical users. This is slightly different from commit messages.

## Code Review

1. *Reviewing code takes priority over writing code*. Code waiting for review means that somebody else is blocked. Be a good teammate. Also, code that is written but not merged is wasted inventory and expensive.