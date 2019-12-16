# Memo

**STUDY [THIS!!](https://www.wlanpedia.org/ko/tech/mac/)**

## Terminologies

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
  - `struct ieee80211_vif` : per-interface data (if == interface)
  - http://www.hep.by/gnu/kernel/80211/API-struct-ieee80211-hw.html
* **(*)AIFS := Acknowledgement IFS**
* **(*)C-MPDU := Coded MAC Protocol Data Unit**
* **(*)A-MPDU := Aggregate MAC Protocol Data Unit**
* **(*)S-MPDU := Single MAC Protocol Data Unit**
* CCA := Clear Channel Assessment or Carrier-Controlled Approach
* TX/RX := Abbreviations for Transmit/Receive
* ACS := Adaptive Channel Selection
  - AC := Access Control ?
* **(*)RIFS := Reduced IFS**
* DMA := Direct Memory Access

##### Brain-fficial Stuff

* vifs/nvifs means virtual interfaces, non-virtual interfaces
* `static int ath9k_conf_tx` is "configure transmission queue" function