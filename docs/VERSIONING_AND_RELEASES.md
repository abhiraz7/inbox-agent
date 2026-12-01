# Versioning and Releases — Git Only

## Decision

Use Git annotated tags as the authoritative release records. No release automation, package registry, binary artifact pipeline or GitHub Actions workflow is required for v1.

A release is a tested commit on `main` identified by an immutable version tag. The tag is pushed to the Git remote. The source remains installable by cloning or checking out that tag.

## Version scheme

Follow Semantic Versioning: `MAJOR.MINOR.PATCH`, with a leading `v` in Git tag names.

- `MAJOR`: incompatible configuration, data or user-facing behavior change.
- `MINOR`: backward-compatible functionality.
- `PATCH`: backward-compatible bug or security fix.

While the product is pre-1.0, use `0.MINOR.PATCH`. Treat the interfaces as evolving; document breaking changes in release notes.

Examples:
- `v0.1.0` — first usable prototype
- `v0.2.0` — adds a compatible capability
- `v0.2.1` — fixes a defect
- `v1.0.0` — first stable daily-driver contract

## What defines the version?

The Git tag is the source of truth. Do not manually duplicate the version in several files.

During early development, use `git describe --tags --dirty` to identify a build relative to the most recent tag. If packaging later requires a version in Python metadata, derive or synchronize it through one documented mechanism.

## Release procedure

1. Ensure the working tree is clean.
2. Ensure the intended release commit is on `main`.
3. Run the full local quality pipeline.
4. Run model evaluation and manual safety acceptance checks.
5. Update the changelog/release notes with user-visible changes, fixes and known limitations.
6. Create an annotated tag on the exact release commit.
7. Inspect the tag and commit.
8. Push the tag to the remote.
9. Verify the remote tag points to the intended commit.

Example:

```sh
git switch main
git pull --ff-only
git status --short
# Run the documented local checks and release acceptance steps.
git log -1 --oneline
git tag -a v0.1.0 -m "Inbox Agent v0.1.0"
git show --no-patch --decorate v0.1.0
git push origin v0.1.0
git ls-remote --tags origin v0.1.0
```

Do not force-move a published release tag. If a release is defective, publish a new patch version and explain the issue.

## Release notes

Maintain a human-written `CHANGELOG.md` with:
- Added
- Changed
- Fixed
- Security
- Known limitations

Keep entries concise and focused on operator-visible changes. Do not claim a feature is production-ready solely because it has been merged.

## Rollback

Rollback means checking out a previous known-good tag and restoring its compatible local configuration/database backup where necessary.

Because database schema changes can make rollback unsafe, every schema change must document:
- whether older application versions can read the new database;
- whether a backup is required before upgrade;
- how to restore the previous database;
- whether the migration is reversible.

Never treat `git checkout` alone as a rollback of local SQLite data.

## What Git does and does not provide

Git provides:
- immutable commit history;
- branches and merges;
- annotated release tags;
- source retrieval by tag;
- a traceable link between a release and its exact source commit.

Git does not provide:
- automated test execution on a remote server;
- binary artifact signing or publishing by itself;
- installation/update delivery to the operator's PC;
- database backup and migration rollback.

Those capabilities remain manual or out of scope until a real requirement justifies them.

## References

- Git annotated tags: https://git-scm.com/docs/git-tag
- Git describe: https://git-scm.com/docs/git-describe
- Git hooks: https://git-scm.com/docs/githooks
- Semantic Versioning: https://semver.org/
