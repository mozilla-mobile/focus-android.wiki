This is a collection of records for "architecturally significant" decisions. [Why?](http://thinkrelevance.com/blog/2011/11/15/documenting-architecture-decisions)

---

# Observing state (LiveData)

* **ADR-3**
* Status: Accepted
* Affected version: 2.0+

## Context

> TODO

## Decision

> TODO

## Consequences

> TODO

---

# Browser engine: GeckoView vs. WebView

* **ADR-2**
* Status: Accepted
* Affected app versions: 1.0+

## Context

> TODO

## Decision

> TODO

## Consequences

> TODO

---

# Minimum supported Android version: 5.0+ (API 21+)

* **ADR-1**
* Status: Accepted
* Affected app versions: 1.0+

## Context

Every app needs to define a minimum supported SDK version. This is usually a trade-off between how many users can be reached ([Android version distribution](https://developer.android.com/about/dashboards/index.html)) and what platform features the app needs to support ([Android API level overview](https://developer.android.com/guide/topics/manifest/uses-sdk-element.html#ApiLevels)).

## Decision

Focus will support Android versions 5 and higher (API 21+). This decisions is primarily driven by the following platform features that are not available on earlier versions of Android:

* [WebView.shouldInterceptRequest()](shouldInterceptRequest): Our content blocking content uses the implementation of the callback that lets us inspect the request object. This implementation is only available on Android 21+.

* [UI features](https://developer.android.com/training/material/shadows-clipping.html) like `elevation` allow us to build and prototype a "material" UI without needing to backport functionality.

## Consequences

* At the point of writing this ADR we will cover 73.4% of the Android market with that decision [(*)](https://developer.android.com/about/dashboards/index.html).

* Android 4.4 (KitKat) still covers 17.1%. Those users can't install and use Focus. While UI features can be backported, the extended WebView APIs can not. Only a GeckoView based version of Focus would be able to support Android 4.4 or lower.

---