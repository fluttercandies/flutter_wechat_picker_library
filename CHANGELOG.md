# CHANGELOG

## Unreleased

**Breaking changes**

* Migrate from `package:flutter/material.dart` and `package:flutter/cupertino.dart` to `material_ui` and `cupertino_ui`.
  Types such as `ThemeData` in the public API now come from `material_ui`.
* Bump the minimum Flutter version to 3.44.0.

## 1.0.7

* Fix color extensions for older Flutter versions.

## 1.0.6

* Improve themes based on Flutter 3.35 breaking changes (and still supports older versions).

## 1.0.5

* Improve code usage consistency with assets.

## 1.0.4

* `LocallyAvailableBuilder` can now build thumbnails with more fields to customize.

## 1.0.3

* Make `LocallyAvailableBuilder.isOriginal` as a required parameter.

## 1.0.2

* Better caught exceptions.

## 1.0.1

* Improve `LocallyAvailableBuilder` with more state display.
* Update descriptions and comments.

## 1.0.0

* Initial release.
