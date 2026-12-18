## 0.0.11 - 2026-12-18

* Replaced deprecated `package:flutter/material.dart` imports (deprecated in Flutter v3.47.0-0.0.pre) with `package:flutter/foundation.dart` and `package:flutter/widgets.dart` to resolve static analysis issues without adding new dependencies.
* Updated the example app to use `package:flutter/widgets.dart` and updated `simple_3d_renderer` in `dev_dependencies` to `^24.0.1`.

## 0.0.10

* Adjustments following updates in the base library (no significant behavior changes).

## 0.0.9

* Updates associated with base library updates (no significant behavior change).

## 0.0.8

* Updates associated with base library updates.
* Minor internal refactoring without API changes.

## 0.0.7

* Updates associated with base library updates.
* Since simple_3d_renderer was only used in the examples, it has been moved to dev_dependencies.

## 0.0.6

* Updated about [issue 1](https://github.com/MasahideMori-SimpleAppli/convert_simple_3d/issues/1).
* One file name was still old, so I fixed it. This change does not normally affect imports.

## 0.0.5

* Updates associated with base library updates.
* Updated minimum SDK version.
* In the toSp3dMaterial method in WFMaterial class, the unconverted value was stored in the Sp3dMaterial option as a reference value, but the color value has been changed to have a leading sharp sign.

## 0.0.4

* Updates associated with base library updates.

## 0.0.3

* Updates associated with base library updates.

## 0.0.2

* Added example.
* Fixed image file loading.

## 0.0.1

* Initial release. This version supports converting Obj files to Sp3dObj.
