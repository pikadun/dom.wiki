# Changelog

## v0.6.0 (2020-05-18)

**New features**
* `textContent` will be parsed rightly by `toString()`.

## v0.6.0 (2020-05-18)

**Breaking changes**
* `Element` class is no longer exported instead of interface.

## v0.5.0 (2020-05-12)

**New features**
* Add `Document.textContent`
* Add `Element.textContent`

**Breaking changes**
* Remove `Document.head`, `Document.body` again.

## v0.4.0 (2020-05-11)

**New features**
* Add `Document.head`, `Document.body`.

**Breaking changes**
* Remove `Document.html`.
* Rename `DOMElement` -> `Element`.

## v0.3.0 (2020-05-08)

**New features**
* Add `Document.getElementsByTagName()`.

**Breaking changes**
* Remove `Document.head`, `Document.body`, you should create them by yourself.

## v0.2.0 (2020-05-08)

**New features**
* Add `DOMElement.insertBefore()`.
