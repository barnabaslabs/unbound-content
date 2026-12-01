# Contributing

Thank you for helping. Unbound Bible is a small, curated library, so contributions are reviewed before they're merged.

## Ways to help

- **Report an error.** Open an issue with the reference (for example `John.3.16`), what it says and what it should say.
- **Improve a study note or article.** Edit it in a branch and open a pull request. One book or one article per pull request keeps review manageable.
- **Offer a resource.** Open an issue first. We'll check the license and whether it fits the library before any work starts.

The Bible texts themselves (BSB, KJV, SBLGNT, WLC) are not edited here. Corrections to them go to their publishers, and we pick up the fix with their next release.

## Before your first pull request

1. Read [docs/content-format.md](docs/content-format.md) for how files are laid out.
2. Read [docs/style-guide.md](docs/style-guide.md) if you're writing or revising notes.
3. Run the validator from `unbound-app` (`python -m unbound validate <path to this repo>`). It must report 0 errors.

## Contributor agreement

By opening a pull request, you agree that:

1. **The work is yours to give.** You wrote it, or you have the right to contribute it.
2. **New work is public domain.** Anything you write that isn't an edit of an existing licensed resource is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
3. **Edits keep the license.** Edits to a resource under CC BY or CC BY-SA are released under that same license.
4. **You may be credited, not required.** We'll list contributors in the resource's record if you'd like to be named.

If you can't agree to these terms for a particular contribution, say so in the pull request and we'll talk it through before merging.
