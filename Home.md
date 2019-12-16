# Memo

**STUDY [THIS!!](https://www.wlanpedia.org/ko/tech/mac/)**

## Terminologies (found in source code)

Need to mark potentially useful terms!

[IEEE 802.11 Standards Dictionary](https://ieeexplore.ieee.org/browse/standards/dictionary?activeStatus=true)

* WOW := Wake On WLAN
* **(*)chanctx := channel context**
  - `struct ath_chanctx` defined in `/ath9k/ath9k.h`
* **(*)softc := normally refers to driver specific software context**
  - `struct ath_softc` defined in `/ath9k/ath9k.h`
  - similar to task_struct??
* ieee80211_*
  - `struct ieee80211_*` : structs about ieee80211 specifications.
  - http://www.hep.by/gnu/kernel/80211/API-struct-ieee80211-hw.html