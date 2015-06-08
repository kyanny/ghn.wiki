Welcome to the ghn wiki!

# How to release

## 1. Bump version (lib/ghn/version.rb)

## 2. rake release

It adds new git tag, push commits and tags, then release newer version of gem at rubygems.org.

## 3. Write release note

template

```
Release v0.0.0: blah blah blah #0

ChangeLog:

* New Features:
  * blah blah blah
* Deleted Features:
  * blah blah blah
* Bugfixes:
  * blah blah blah
Thank you very much for [Contributors](https://github.com/kyanny/ghn/blob/master/CONTRIBUTORS.md)!
```