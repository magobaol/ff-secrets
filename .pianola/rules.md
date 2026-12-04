# Rules
## All agents
- Code, comments, documents and commit messages in English; text files in UTF-8.
- Issues are cited as `#N`.

## Coordinator
<!-- Read by the coordinator. Put here rules about which issues to start and in which order, for example: "Issues that change the command-line interface must not run together." -->

## Issue manager
<!-- Read by the issue manager. Put here rules about how an issue is carried to its end, for example: "After a merge, check that make install still works." -->

## Developer
<!-- Read by the developer. Put here rules about how the code of an issue is written and tried, for example: "Never run make install: it overwrites the ff-secrets command installed on this machine." -->

## Reviewer
<!-- Read by the reviewer. Put here checks specific to this project, for example: "Check that no secret value is printed in logs or error messages." -->

## Risk
High:
- personal data, passwords, access, security
- database migrations and constraints, non-reversible operations
- concurrency and rules across several aggregates
- production: infrastructure, deployment, secrets, backups
- texts that reach the end users (emails, privacy notice)
- foundations on which many other issues rely

Low: the rest (read-only pages, lists, small rules with clear tests, tools).

Sensitive paths: migrations, security configuration, Compose files, workflows, environment files, Makefile.
