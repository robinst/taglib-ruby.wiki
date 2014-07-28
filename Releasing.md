## Checks

Make sure the tests pass, the gemspec lists all files and the gem installs:

    rake clean compile test
    rake gemspec_check
    rake install

## Release

Create release commits:

* Update `CHANGES.md` and commit
* Bump version in `lib/taglib/version.rb` and commit

Create the Windows binary gem:

    rake clean cross native gem

The gem will end up in `pkg/taglib-ruby-VERSION-x86-mingw32.gem`. Test it by installing it on Windows and running the tests in the installation directory.

Tag and push the release:

    rake release

Push the Windows binary gem:

    gem push pkg/taglib-ruby-VERSION-x86-mingw32.gem

## After release

* Announce on Twitter
* Make sure website is up-to-date (e.g. listed features)