Major update version

# Improvements

* Drop tracking system was completely redesigned.
* Added built-in support for migrations from older versions (Contributed from m42a)
* Added support for the HV Font Engine

# Changes

* Renamed the tab to 'Drops' from 'Item Drops'
* Renamed the tab to 'Database' from 'Monster Database'
* Renamed the option 'Track Drops' from 'Track Item Drops'
* The option 'Track Arena Rewards' is removed and the function is integrated to the option 'Track Drops'.
* The tab 'Arena Rewards' is removed and the function is integrated to the tab 'Drops'.
* Drop statistics report can be narrowd down by the dropdown of 'Obtained From', 'Difficulty' and 'Battle Type'.
* Item drops and equipment drops will be recorded on Indexeddb. They can be exported and imported.
* Past events in battle log that skipped due to some browser issues will be processed. (Contributed from m42a)
* Removed obsolete difficulties
* The limitations of using the HV Font Engine are removed.

# Bug fixes

# Resolved issues

* Monster's skills will be recorded to the database.
* Warnings when Absorbing Ward has triggered will work.
* Warnings before starting Challenges will work.

# Known issues
* Battle Stats and Effect Expiring Warnings does still not support HV 0.76.