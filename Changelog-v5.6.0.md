Major update version

# Improvements

* The drop tracking system was completely redesigned.  
  **Not that the data of drops and rewards for older versions will be cleared.**
* Added built-in support for migrations from older versions (Contributed from m42a)
* Added support for the HV Font Engine

# Changes

* General
  * The width of the HV STAT dialog was expanded a bit.
  * The tab 'Arena Rewards' is removed and the function is integrated to the tab 'Drops'.
  * Past events in battle log that skipped due to some browser issues will be processed. (Contributed from m42a)
  * Removed obsolete difficulties
  * The limitations of using the HV Font Engine are removed.
* Warning System
  * Alerts are no longer shown when using a Mystic Gem if the option "Alert when channeling is gained" is on.
  * Effect Expiring Warnings of Chain 1 and Chain 2 are no longer shown if the related skill is not available.

* Drops tab
  * Renamed the tab to 'Drops' from 'Item Drops'
  * New items from HV 0.76 are supported.
  * Drop statistics report can be narrowd down by the dropdown lists.
* Shrine tab
  * Added 'Elixers' and removed 'Ability Points'
* Database tab
  * Renamed the tab to 'Database' from 'Monster Database'
  * Item drops and equipment drops will be recorded on Indexeddb. They can be exported and imported.
* Settings tab
  * Renamed the option 'Track Drops' from 'Track Item Drops'
  * The option 'Track Arena Rewards' is removed and the function is integrated to the option 'Track Drops'.

# Resolved issues

* Monster's skills will be recorded to the database.
* Alerts when Absorbing Ward triggers will work.
* Warnings before starting Challenges will work.

# Known issues
* Battle Stats and Effect Expiring Warnings does still not support HV 0.76.