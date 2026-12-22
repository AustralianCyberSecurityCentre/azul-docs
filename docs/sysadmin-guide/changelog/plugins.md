# Changelog for Azul Plugins

| Date       | Repository         | Title                                                                                |
| ---------- | ------------------ | ------------------------------------------------------------------------------------ |
| 2026-12-22 | retrohunt            | feat: Remove index.ingest from retrohunt ..130.    |
| 2026-12-21 | virustotal           | feat: update to fix issues ..133.                  |
| 2026-12-15 | maco                 | feat: Add support for new Maco fields ..125.       |
| 2026-12-04 | lief                 | fix: improper  feature value data type ..125.      |
| 2026-12-04 | lief                 | fix: overly long function names ..126.             |
| 2026-11-23 | lief                 | fix: PE subsystem parse ..121.                     |
| 2026-11-16 | yara                 | fix: catch errors during scan phase ..110.         |
| 2026-10-26 | virustotal           | fix: fix panic in vt filefeed when using azure ..117. |
| 2026-10-23 | tika                 | feat: upgrade tika to 3.3.3.0 ..95.                |
| 2026-10-21 | entropy              | feat: upgrade golang to 1.27.3 ..105.              |
| 2026-10-21 | goinfo               | feat: upgrade golang to 1.27.3 ..105.              |
| 2026-10-19 | malcarve             | fix: ingestion error due to bad ports on embedded.urls ..82. |
| 2026-10-16 | lookback             | feat: upgrade all lock files. ..31.                |
| 2026-10-16 | goinfo               | feat: upgrade crypto ..103.                        |
| 2026-10-16 | entropy              | feat: upgrade crypto ..103.                        |
| 2026-10-16 | virustotal           | feat: upgrade crypto ..114.                        |
| 2026-10-15 | report-feeds         | feat: Adds two new feed sources ..67.              |
| 2026-10-08 | lief                 | fix: feature types ..103.                          |
| 2026-10-06 | virustotal           | fix: ensure sourced events always have a security ..102. |
| 2026-09-28 | email                | fix: magic 48 fails badly. ..96.                   |
| 2026-09-27 | email                | feat: upgrade file magic ..95.                     |
| 2026-09-22 | lief                 | fix: Many and too large exports ..98.              |
| 2026-09-21 | email                | fix: Issues found in QA of new mail extractor ..90. |
| 2026-09-20 | malcarve             | feat: update feature types ..66.                   |
| 2026-09-18 | lief                 | feat: update feature types ..95.                   |
| 2026-09-18 | cape                 | feat: update feature types ..80.                   |
| 2026-09-18 | virustotal           | feat: update path and url mappings. ..95.          |
| 2026-09-18 | maco                 | feat: update feature types ..99.                   |
| 2026-09-18 | android-parser       | feat: update feature types ..93.                   |
| 2026-09-17 | python               | feat: remove unused Uri and Path ..73.             |
| 2026-09-17 | pdftools             | feat: remove unused Uri and Path ..82.             |
| 2026-09-17 | lookback             | feat: remove unused Uri and Path ..26.             |
| 2026-09-17 | entrypointcheck      | feat: remove unused Uri and Path ..89.             |
| 2026-09-17 | tika                 | feat: remove unused Uri and Path ..84.             |
| 2026-09-17 | richid               | feat: remove unused Uri and Path ..87.             |
| 2026-09-17 | lief                 | feat: remove unused Uri and Path ..94.             |
| 2026-09-17 | certificates         | feat: remove unused Uri and Path ..93.             |
| 2026-09-17 | maco                 | feat: remove unused Uri and Path ..98.             |
| 2026-09-17 | qrcode               | feat: remove unused Uri and Path ..91.             |
| 2026-09-17 | script-decoder       | feat: remove unused Uri and Path ..94.             |
| 2026-09-17 | shortcut             | feat: remove unused Uri and Path ..83.             |
| 2026-09-17 | build-time-strings   | feat: remove unused Uri and Path ..81.             |
| 2026-09-17 | email                | feat: ole.email.parser.upgrade ..76.               |
| 2026-09-13 | virustotal           | feat: download from VT or Blob storage ..89.       |
| 2026-09-11 | yara                 | feat: make yarax more resilient ..90.              |
| 2026-09-02 | yara                 | feat: upgrade yara.x and add regression for private rule values. ..85. |
| 2026-09-02 | unbox                | fix: ensure child filename doesn.t have surrogates. ..88. |
| 2026-09-02 | cape                 | feat: make cape api key secret. ..72.              |
| 2026-09-01 | maco                 | feat: Add mapping for salt and password in Encryption objects ..93. |
| 2026-08-26 | maco                 | feat: remove git hash from version. ..86.          |
| 2026-08-25 | maco                 | feat: use last.modified for child maco version. ..85. |
| 2026-08-21 | python               | fix: remove uncompyle6. cleanup test cases ..60.   |
| 2026-08-20 | unbox                | feat: make a bad file name be a feature. ..72.     |
| 2026-08-20 | python               | fix: pycdc decompilation issues ..59.              |
| 2026-08-18 | unbox                | fix: unbox handelling labels with surrogates in their names. ..71. |
| 2026-08-17 | maco                 | fix: make a warning not a feature. ..70.           |
| 2026-08-13 | retrohunt            | fix: simplify broadphase ..80.                     |
| 2026-08-13 | python               | feat: update python decompiler to pycdc ..40.      |
| 2026-08-04 | retrohunt            | fix: revert redis version ..79.                    |
| 2026-08-03 | retrohunt            | fix: simplify threadpoolexec operation ..75.       |
| 2026-07-30 | retrohunt            | fix: add mem logging ..74.                         |
| 2026-07-28 | cape                 | fix: change to a more suitable CAPE contactable URL ..39. |
| 2026-07-28 | retrohunt            | feat: bumb ingester version ..73.                  |
| 2026-07-28 | yara                 | feat: add option to exclude raw rules upload ..52. |
| 2026-07-27 | index-coincidence    | feat: enable ty. upgrade uv.lock ..42.             |
| 2026-07-24 | unbox                | feat: enable ty. upgrade uv.lock ..44.             |
| 2026-07-24 | retrohunt            | feat: broad search optimisation ..59.              |
| 2026-07-24 | report-feeds         | feat: enable ty. upgrade uv.lock ..20.             |
| 2026-07-24 | maco                 | feat: enable ty. update uv.lock ..50.              |
| 2026-07-24 | portex               | feat: enable ty. upgrade uv.lock ..42.             |
| 2026-07-23 | email                | feat: enable ty. upgrade uv.lock ..43.             |
| 2026-07-23 | pdftools             | feat: enable ty. upgrade uv.lock ..45.             |
| 2026-07-22 | python               | feat: enable ty. upgrade uv.lock ..31.             |
| 2026-07-22 | yara                 | feat: enable ty. upgrade uv.lock ..42.             |
| 2026-07-22 | tika                 | feat: enable ty. upgrade uv.lock ..42.             |
| 2026-07-22 | shortcut             | feat: enable ty. upgrade uv.lock ..37.             |
| 2026-07-22 | truncated            | feat: enable ty. upgrade uv.lock ..39.             |
| 2026-07-22 | suricata             | feat: enable ty. upgrade uv.lock ..42.             |
| 2026-07-22 | richid               | feat: enable ty. upgrade uv.lock ..40.             |
| 2026-07-22 | repeated-bytes       | feat: enable ty. upgrade uv.lock ..37.             |
| 2026-07-22 | qrcode               | feat: enable ty. upgrade uv.lock ..43.             |
| 2026-07-21 | nsrl                 | feat: enable ty. upgrade uv.lock ..37.             |
| 2026-07-21 | netinfo              | feat: enable ty. upgrade uv.lock ..44.             |
| 2026-07-21 | lief                 | feat: enable ty. upgrade uv.lock ..45.             |
| 2026-07-21 | mandiant-capa        | feat: enable ty. upgrade uv.lock ..21.             |
| 2026-07-21 | malcarve             | feat: enable ty. upgrade uv.lock ..16.             |
| 2026-07-21 | maco                 | fix: don.t show protocol only. ..49.               |
| 2026-07-21 | lookback             | feat: enable ty. upgrade uv.lock ..12.             |
| 2026-07-20 | js-deobf             | feat: enable ty. upgrade uv.lock ..26.             |
| 2026-07-20 | floss                | feat: enable ty. upgrade uv.lock ..41.             |
| 2026-07-20 | ghidra               | feat: enable ty. upgrade uv.lock ..36.             |
| 2026-07-20 | image-convert        | feat: enable ty. upgrade uv.lock ..40.             |
| 2026-07-20 | export-hashes        | feat: enable ty. upgrade uv.lock ..44.             |
| 2026-07-20 | exiftool             | feat: enable ty. upgrade uv.lock ..44.             |
| 2026-07-20 | entrypointcheck      | feat: enable ty. upgrade uv.lock ..43.             |
| 2026-07-20 | cape                 | feat: upgrade uv.lock. enable ty ..27.             |
| 2026-07-20 | dotnet-deob          | feat: enable ty. upgrade uv.lock ..35.             |
| 2026-07-20 | android-parser       | feat: enable ty ..40.                              |
| 2026-07-20 | dotnet-decompiler    | feat: enable ty. upgrade uv.lock ..32.             |
| 2026-07-20 | assemblyline         | feat: enable ty ..42.                              |
| 2026-07-20 | alphabets            | feat: remove ..exit.zero from ty check. update test accordingly ..36. |
| 2026-07-20 | certificates         | feat: enable ty. upgrade uv.lock ..41.             |
| 2026-07-15 | de4dot               | feat: enable ty. upgrade uv.lock ..30.             |
| 2026-07-15 | debloat              | feat: enable ty. upgrade uv.lock ..35.             |
| 2026-07-15 | build-time-strings   | feat: enable ty ..31.                              |
| 2026-07-14 | virustotal           | feat: allow filtering of non malicous files. ..64. |
| 2026-07-13 | assemblyline         | feat: guarantee full tree inspection for AL client. ..40. |
| 2026-07-08 | js-deobf             | feat: change js deobf plugin to webcrack ..20.     |
| 2026-06-26 | yara                 | fix: yara ingest fails on too many streams. ..36.  |
| 2026-06-12 | retrohunt            | fix: add new intervals to bucket ..61.             |
| 2026-06-11 | maco                 | feat: add partial completion support. ..43.        |
| 2026-06-10 | retrohunt            | feat: add more metrics ..60.                       |
| 2026-06-08 | retrohunt            | fix: fix cronjob ..57.                             |
| 2026-06-05 | retrohunt            | fix: fix return type ..56.                         |
| 2026-06-04 | retrohunt            | fix: enum issue ..54.                              |
| 2026-06-04 | js-deobf             | feat: additional lock file maintenance ..19.       |
| 2026-06-04 | python               | feat: additional lock file maintenance. ..24.      |
| 2026-06-04 | ghidra               | feat: additional lock file maintenance. ..30.      |
| 2026-06-04 | lookback             | feat: additional lock file maintenance. ..11.      |
| 2026-06-04 | truncated            | feat: additional lock file maintenance. ..33.      |
| 2026-06-04 | dotnet-decompiler    | feat: additional lock file maintenance. ..30.      |
| 2026-06-04 | richid               | feat: additional lock file maintenance. ..34.      |
| 2026-06-04 | repeated-bytes       | feat: additional lock file maintenance. ..31.      |
| 2026-06-04 | nsrl                 | feat: additional lock file maintenance. ..31.      |
| 2026-06-04 | debloat              | feat: additional lock file maintenance. ..33.      |
| 2026-06-04 | malcarve             | feat: additional lock file maintenance. ..9.       |
| 2026-06-04 | image-convert        | feat: additional lock file maintenance. ..34.      |
| 2026-06-03 | virustotal           | fix: settings not loading correctly. ..52.         |
| 2026-06-02 | virustotal           | feat: filter input events based on security. ..51. |
| 2026-05-25 | mandiant-capa        | feat: upgrading flare.capa ..14.                   |
| 2026-05-25 | maco                 | feat: remove yara python ..41.                     |
| 2026-05-20 | virustotal           | feat: ensure download event source path isnt modified ..44. |
| 2026-05-20 | maco                 | feat: add maco version to plugin config ..40.      |
| 2026-05-12 | retrohunt            | fix: fix check hashes functionality ..49.          |
| 2026-05-07 | yara                 | fix: yara events too large for dispatcher. ..34.   |
| 2026-04-30 | retrohunt            | fix: remove restapi trigger ..46.                  |
| 2026-04-29 | retrohunt            | fix: fix api calls ..35.                           |
| 2026-04-28 | yara                 | feat: include yara hits as streams. ..25.          |
| 2026-04-28 | retrohunt            | fix: retrohunt timing buckets ..21.                |
| 2026-04-20 | maco                 | added line for dead drop resolver feature in connections ..26. |
| 2026-04-20 | retrohunt            | fix: fix endpoints ..34.                           |
| 2026-04-17 | pdftools             | feat: upgrade didier scripts. ..12.                |
| 2026-04-17 | ghidra               | feat: upgrade ghidra ..13.                         |
| 2026-04-17 | unbox                | feat: upgrade 7zip ..14.                           |
| 2026-04-17 | netinfo              | feat: upgrade with latest ja3 changes. ..11.       |
| 2026-04-17 | script-decoder       | feat: cleanup all the un.used didier libraries. ..11. |
| 2026-04-17 | repeated-bytes       | feat: remove black badge ..10.                     |
| 2026-04-17 | suricata             | feat: upgrade suricata to version 8. ..11.         |
| 2026-04-17 | yara                 | fix: add openssh.client to debian.txt ..11.        |
| 2026-04-17 | maco                 | fix: add openssh.client to debian.txt ..12.        |
| 2026-04-17 | suricata             | fix: add openssh.client to debian.txt ..10.        |
| 2026-04-16 | retrohunt            | fix: fix divisor ..25.                             |
| 2026-04-16 | retrohunt            | feat: fix stale job collection ..13.               |
| 2026-04-15 | alphabets            | fix: dockerfile was missing semicolon. ..13.       |
| 2026-04-10 | alphabets            | fix: dockerfile was missing semicolon. ..13.       |
| 2026-04-10 | retrohunt            | fix: dockerfile was missing semicolon. ..20.       |
| 2026-04-10 | js-deobf             | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | unbox                | fix: dockerfile was missing semicolon. ..12.       |
| 2026-04-10 | floss                | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | tika                 | fix: dockerfile was missing semicolon. ..12.       |
| 2026-04-10 | python               | fix: dockerfile was missing semicolon. ..13.       |
| 2026-04-10 | dotnet-deob          | fix: dockerfile was missing semicolon. ..10.       |
| 2026-04-10 | dotnet-decompiler    | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | image-convert        | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | de4dot               | fix: dockerfile was missing semicolon. ..10.       |
| 2026-04-10 | export-hashes        | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | entrypointcheck      | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | android-parser       | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | portex               | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | richid               | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | repeated-bytes       | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | yara                 | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | script-decoder       | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | suricata             | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | email                | fix: dockerfile was missing semicolon. ..11.       |
| 2026-04-10 | nsrl                 | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | cape                 | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | lookback             | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | qrcode               | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | netinfo              | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | exiftool             | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | alphabets            | fix: dockerfile was missing semicolon. ..13.       |
| 2026-04-10 | lief                 | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | office               | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | build-time-strings   | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | shortcut             | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | assemblyline         | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | truncated            | fix: dockerfile was missing semicolon. ..9.        |
| 2026-04-10 | index-coincidence    | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | malcarve             | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | pdftools             | fix: dockerfile was missing semicolon. ..10.       |
| 2026-04-10 | debloat              | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-10 | certificates         | fix: dockerfile was missing semicolon. ..8.        |
| 2026-04-09 | nsrl                 | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | dotnet-decompiler    | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | floss                | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | js-deobf             | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | python               | feat: exclude newer python packages. ..12.         |
| 2026-04-09 | email                | feat: exclude newer python packages. ..10.         |
| 2026-04-09 | alphabets            | feat: exclude newer python packages. ..12.         |
| 2026-04-09 | image-convert        | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | ghidra               | feat: exclude newer python packages. ..10.         |
| 2026-04-09 | dotnet-deob          | feat: exclude newer python packages. ..9.          |
| 2026-04-09 | exiftool             | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | assemblyline         | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | alphabets            | feat: exclude newer python packages. ..12.         |
| 2026-04-09 | debloat              | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | maco                 | feat: exclude newer python packages. ..9.          |
| 2026-04-09 | tika                 | feat: exclude newer python packages. ..11.         |
| 2026-04-09 | lief                 | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | entrypointcheck      | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | index-coincidence    | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | malcarve             | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | office               | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | build-time-strings   | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | cape                 | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | android-parser       | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | pdftools             | feat: exclude newer python packages. ..9.          |
| 2026-04-09 | qrcode               | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | lookback             | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | portex               | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | unbox                | feat: exclude newer python packages. ..11.         |
| 2026-04-09 | script-decoder       | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | truncated            | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | shortcut             | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | suricata             | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | repeated-bytes       | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | yara                 | feat: exclude newer python packages. ..8.          |
| 2026-04-09 | richid               | feat: exclude newer python packages. ..7.          |
| 2026-04-09 | retrohunt            | feat: exclude newer python packages. ..19.         |
| 2026-04-08 | retrohunt            | feat: timing for retrohunt using Prometheus ..10.  |
| 2026-04-02 | goinfo               | feat: remove go private. ..15.                     |
| 2026-04-02 | entropy              | feat: remove go private. ..15.                     |
| 2026-04-02 | virustotal           | feat: remove go private. ..19.                     |
| 2026-03-30 | retrohunt            | fix: templateResponse funciton now requires keyword arguments ..18. |
| 2026-03-23 | virustotal           | feat: try and force major updates to update p      |
| 2026-03-20 | alphabets            | feat: include offset and size of alphabet ..10.    |
| 2026-03-19 | office               | feat: upgrade file to 47 ..6.                      |
| 2026-03-16 | retrohunt            | feat: fixed worker not gettings stale jobs ..11.   |
| 2026-03-15 | python               | fix: remove debugging print statements. ..8.       |
| 2026-03-13 | python               | feat: prevent un.necessary reads into memory ..9.  |
| 2026-03-13 | virustotal           | feat: upgrade bedrock to version 11. ..8.          |
| 2026-03-13 | goinfo               | feat: upgrade bedrock to version 11. ..9.          |
| 2026-03-13 | entropy              | feat: upgrade bedrock to version 11. ..8.          |
| 2026-03-11 | retrohunt            | feat: replace dispatcher and kafka with redis ..8. |
| 2026-03-10 | netinfo              | feat: add ja4 ..6.                                 |
| 2026-03-09 | virustotal           | feat: upgrade golang to 1.26 ..7.                  |
| 2026-03-09 | goinfo               | feat: upgrade golang to 1.26 ..8.                  |
| 2026-03-09 | entropy              | feat: upgrade golang to 1.26 ..7.                  |
| 2026-03-06 | alphabets            | feat: include offset and size of alphabet ..10.    |
| 2026-03-06 | maco                 | fix: attempt to fix extractor that needs pkg.resource. ..7. |
| 2026-03-06 | email                | feat: swap to gpl license v3 ..6.                  |
| 2026-03-03 | retrohunt            | fix: update outdated readme.md ..9.                |
| 2026-03-03 | floss                | fix: update outdated readme.md ..6.                |
| 2026-03-03 | image-convert        | fix: update outdated readme.md ..5.                |
| 2026-03-03 | debloat              | fix: update outdated readme.md ..5.                |
| 2026-03-03 | lief                 | fix: update outdated readme.md ..5.                |
| 2026-03-03 | nsrl                 | fix: update outdated readme.md ..6.                |
| 2026-03-03 | js-deobf             | fix: update outdated readme.md ..5.                |
| 2026-03-03 | cape                 | fix: update outdated readme.md ..6.                |
| 2026-03-03 | assemblyline         | fix: update outdated readme.md ..6.                |
| 2026-03-03 | maco                 | fix: update outdated readme.md ..6.                |
| 2026-03-03 | lookback             | fix: update outdated readme.md ..5.                |
| 2026-03-03 | exiftool             | fix: update outdated readme.md ..5.                |
| 2026-03-03 | malcarve             | fix: update outdated readme.md ..5.                |
| 2026-03-03 | android-parser       | fix: update outdated readme.md ..5.                |
| 2026-03-03 | index-coincidence    | fix: update outdated readme.md ..5.                |
| 2026-03-03 | portex               | fix: update outdated readme.md ..5.                |
| 2026-03-03 | de4dot               | fix: update outdated readme.md ..7.                |
| 2026-03-03 | certificates         | fix: update outdated readme.md ..5.                |
| 2026-03-03 | email                | fix: update outdated readme.md ..5.                |
| 2026-03-03 | alphabets            | feat: switch to uv. ruff and enable ty in audit mode ..8. |
| 2026-03-03 | export-hashes        | fix: update outdated readme.md ..5.                |
| 2026-03-03 | dotnet-decompiler    | fix: update outdated readme.md ..6.                |
| 2026-03-03 | tika                 | fix: update outdated readme.md ..7.                |
| 2026-03-03 | python               | fix: update outdated readme.md ..7.                |
| 2026-03-03 | mandiant-capa        | fix: update outdated readme.md ..6.                |
| 2026-03-03 | repeated-bytes       | fix: update outdated readme.md ..5.                |
| 2026-03-03 | shortcut             | fix: update outdated readme.md ..5.                |
| 2026-03-03 | richid               | fix: update outdated readme.md ..5.                |
| 2026-03-03 | netinfo              | fix: update outdated readme.md ..5.                |
| 2026-03-03 | pdftools             | fix: update outdated readme.md ..7.                |
| 2026-03-03 | script-decoder       | fix: update outdated readme.md ..6.                |
| 2026-03-03 | qrcode               | fix: update outdated readme.md ..5.                |
| 2026-03-03 | unbox                | fix: update outdated readme.md ..7.                |
| 2026-03-03 | yara                 | fix: update outdated readme.md ..5.                |
| 2026-03-03 | entrypointcheck      | fix: update outdated readme.md ..5.                |
| 2026-03-03 | ghidra               | fix: update outdated readme.md ..8.                |
| 2026-03-03 | suricata             | fix: update outdated readme.md ..5.                |
| 2026-03-03 | truncated            | fix: update outdated readme.md ..5.                |
| 2026-03-03 | office               | fix: update outdated readme.md ..5.                |
| 2026-03-03 | build-time-strings   | fix: update outdated readme.md ..5.                |
| 2026-03-03 | alphabets            | fix: update outdated readme.md ..9.                |
| 2026-02-26 | tika                 | feat: update test ..6.                             |
| 2026-02-16 | retrohunt            | fix: remove azul security. ..7.                    |
| 2026-02-12 | retrohunt            | fix: bedrock exception import change. ..6.         |
| 2026-02-12 | unbox                | feat: remove reliance on pkg.resource ..6.         |
| 2026-02-12 | script-decoder       | feat: remove reliance on pkg.resource ..5.         |
| 2026-02-12 | pdftools             | feat: remove reliance on pkg.resource ..6.         |
| 2026-02-03 | alphabets            | feat: switch to uv. ruff and enable ty in audit mode ..8. |
| 2026-02-03 | cape                 | feat: switch to uv. ruff and enable ty in audit mode ..5. |
| 2026-02-03 | assemblyline         | feat: switch to uv. ruff and enable ty in audit mode ..5. |
| 2026-02-03 | build-time-strings   | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | android-parser       | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | alphabets            | feat: switch to uv. ruff and enable ty in audit mode ..8. |
| 2026-02-03 | floss                | feat: switch to uv. ruff and enable ty in audit mode ..5. |
| 2026-02-03 | dotnet-deob          | feat: switch to uv. ruff and enable ty in audit mode ..6. |
| 2026-02-03 | js-deobf             | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | de4dot               | feat: switch to uv. ruff and enable ty in audit mode ..6. |
| 2026-02-03 | entrypointcheck      | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | dotnet-decompiler    | feat: switch to uv. ruff and enable ty in audit mode ..5. |
| 2026-02-03 | netinfo              | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | email                | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | exiftool             | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | ghidra               | feat: switch to uv. ruff and enable ty in audit mode ..7. |
| 2026-02-03 | debloat              | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | python               | feat: switch to uv. ruff and enable ty in audit mode ..6. |
| 2026-02-03 | mandiant-capa        | feat: switch to uv. ruff and enable ty in audit mode ..5. |
| 2026-02-03 | export-hashes        | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | index-coincidence    | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | lief                 | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | retrohunt            | fix: additional lint changes. ..5.                 |
| 2026-02-03 | image-convert        | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | nsrl                 | feat: switch to uv. ruff and enable ty in audit mode ..5. |
| 2026-02-03 | portex               | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | pdftools             | feat: switch to uv. ruff and enable ty in audit mode ..5. |
| 2026-02-03 | richid               | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | lookback             | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | office               | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | maco                 | feat: switch to uv. ruff and enable ty in audit mode ..5. |
| 2026-02-03 | malcarve             | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | qrcode               | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | alphabets            | feat: fix linting ..7.                             |
| 2026-02-03 | tika                 | feat: switch to uv. ruff and enable ty in audit mode ..5. |
| 2026-02-03 | repeated-bytes       | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | unbox                | feat: switch to uv. ruff and enable ty in audit mode ..5. |
| 2026-02-03 | suricata             | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | truncated            | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | yara                 | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-02-03 | shortcut             | feat: switch to uv. ruff and enable ty in audit mode ..4. |
| 2026-01-20 | entropy              | feat: upgrade bedrock. ..6.                        |
| 2026-01-20 | goinfo               | feat: upgrade bedrock to v10.10 ..7.               |
| 2026-01-20 | floss                | feat: fix linting ..4.                             |
| 2026-01-19 | python               | feat: fix linting ..5.                             |
| 2026-01-19 | mandiant-capa        | feat: fix linting ..4.                             |
| 2026-01-19 | unbox                | feat: fix linting ..4.                             |
| 2026-01-19 | netinfo              | feat: fix linting ..3.                             |
| 2026-01-19 | suricata             | feat: fix linting ..3.                             |
| 2026-01-19 | maco                 | feat: fix linting ..4.                             |
| 2026-01-19 | image-convert        | feat: fix linting ..3.                             |
| 2026-01-19 | js-deobf             | feat: fix linting ..3.                             |
| 2026-01-19 | retrohunt            | feat: fix linting ..3.                             |
| 2026-01-19 | dotnet-deob          | feat: fix linting ..5.                             |
| 2026-01-19 | pdftools             | feat: fix linting ..4.                             |
| 2026-01-19 | richid               | feat: fix linting ..3.                             |
| 2026-01-19 | nsrl                 | feat: fix linting ..4.                             |
| 2026-01-19 | tika                 | feat: fix linting ..4.                             |
| 2026-01-19 | debloat              | feat: fix linting ..3.                             |
| 2026-01-19 | ghidra               | feat: fix linting ..6.                             |
| 2026-01-19 | lief                 | feat: fix linting ..3.                             |
| 2026-01-19 | script-decoder       | feat: fix linting ..3.                             |
| 2026-01-19 | exiftool             | feat: fix linting ..3.                             |
| 2026-01-19 | portex               | feat: fix linting ..3.                             |
| 2026-01-19 | office               | feat: fix linting ..3.                             |
| 2026-01-19 | shortcut             | feat: fix linting ..3.                             |
| 2026-01-19 | yara                 | feat: fix linting ..3.                             |
| 2026-01-19 | malcarve             | feat: fix linting ..3.                             |
| 2026-01-19 | repeated-bytes       | feat: fix linting ..3.                             |
| 2026-01-19 | de4dot               | feat: fix linting ..5.                             |
| 2026-01-19 | lookback             | feat: fix linting ..3.                             |
| 2026-01-19 | entrypointcheck      | feat: fix linting ..3.                             |
| 2026-01-19 | build-time-strings   | feat: fix linting ..3.                             |
| 2026-01-19 | truncated            | feat: fix linting ..3.                             |
| 2026-01-19 | alphabets            | feat: fix linting ..7.                             |
| 2026-01-19 | index-coincidence    | feat: fix linting ..3.                             |
| 2026-01-19 | qrcode               | feat: fix linting ..3.                             |
| 2026-01-14 | assemblyline         | feat: remove file.format.legacy. ..3.              |
| 2026-01-14 | virustotal           | feat: remove file.format.legacy. ..6.              |
| 2025-12-18 | goinfo               | feat: upgrade bedrock to v10 ..6.                  |
| 2025-12-18 | virustotal           | feat: upgrade bedrock to v10 ..5.                  |
| 2025-12-18 | entropy              | feat: upgrade bedrock to v10 ..5.                  |
| 2025-12-16 | floss                | fix: no pyinstaller flare.floss ..3.               |
| 2025-12-16 | entropy              | feat: upgrade bedrock. ..4.                        |
| 2025-12-16 | virustotal           | feat: upgrade bedrock. ..4.                        |
| 2025-12-16 | goinfo               | feat: upgrade bedrock. ..5.                        |
| 2025-12-09 | ghidra               | feat: upgrade ghidra to version 12. ..5.           |
| 2025-12-09 | mandiant-capa        | feat: upgrade flare capa to version 9.3.1. ..3.    |
| 2025-12-02 | tika                 | fix: better support for larger Tika content ..3.   |
| 2025-11-26 | dotnet-deob          | feat: add link to fork. ..4.                       |
| 2025-11-25 | alphabets            | fix: mirroring ..5.                                |
| 2025-11-25 | alphabets            | fix: mirroring ..5.                                |
| 2025-11-25 | alphabets            | fix: mirroring ..5.                                |
| 2025-11-24 | dotnet-deob          | feat: upgrade debian to 13. ..3.                   |
| 2025-11-24 | dotnet-decompiler    | feat: upgrade to dotnet 10. ..3.                   |
| 2025-11-24 | python               | feat: merge and rename plugins. ..3.               |
| 2025-11-24 | de4dot               | feat: upgrade de4dot to dotnet 8 ..4.              |
| 2025-11-24 | unbox                | feat: remove python related multi.plugins ..3.     |
| 2025-11-19 | maco                 | feat: Allow maco config features on children ..3.  |
| 2025-11-18 | export-hashes        | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | mandiant-capa        | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | assemblyline         | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | dotnet-deob          | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | malcarve             | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | lief                 | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | js-deobf             | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | de4dot               | feat: add mirroring pipeline. ..3.                 |
| 2025-11-18 | debloat              | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | email                | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | floss                | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | tika                 | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | image-convert        | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | entrypointcheck      | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | lookback             | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | index-coincidence    | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | certificates         | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | dotnet-decompiler    | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | retrohunt            | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | python-decompiler    | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | android-parser       | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | entropy              | feat: add mirroring pipeline. ..3.                 |
| 2025-11-18 | pdftools             | feat: add mirroring pipeline. ..3.                 |
| 2025-11-18 | build-time-strings   | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | netinfo              | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | repeated-bytes       | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | truncated            | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | shortcut             | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | office               | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | unbox                | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | suricata             | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | nsrl                 | feat: add mirroring pipeline. ..3.                 |
| 2025-11-18 | maco                 | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | script-decoder       | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | goinfo               | feat: add mirroring pipeline. ..4.                 |
| 2025-11-18 | qrcode               | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | yara                 | feat: add mirroring pipeline. ..2.                 |
| 2025-11-18 | virustotal           | feat: add mirroring pipeline. ..3.                 |
| 2025-11-18 | alphabets            | fix: mirroring ..5.                                |
