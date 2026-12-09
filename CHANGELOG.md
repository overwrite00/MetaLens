# Changelog

All notable changes to MetaLens are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) — `MAJOR.MINOR.PATCH`.

---

## [Unreleased] — Next Release

### Roadmap

- [ ] **Batch Edit** — Apply a field change to multiple selected files at once
- [ ] **Search/Filter Bar** — Filter the file list by name or extension

### Security

- Updated the Electron packaging toolchain to use patched versions of `tar`, `glob` 14,
  `minimatch`, `cross-spawn`, and `ws`. Building from source requires Node.js 22.22.2+
  on the 22 line, 24.15+ on the 24 line, or Node.js 26+.

### Dependencies
- Updated Electron to 45.5.0, FastAPI to 0.165.0, Uvicorn to 0.55.0, and pypdf to 7.2.0.
- Updated Vite to 8.4.0, the React plugin to 6.3.0, Vitest to 5.1.2, jsdom to 31.0.1,
  and Tailwind CSS to 4.3.5.
- Updated HTTPX to 0.29.0 and pytest-asyncio to 1.5.0 for Python tests.

### CI/CD
- Updated CodeQL Action to 4.39.5 and GitHub Release Action to 3.0.4.

---

## [0.5.0] — 2026-11-04

### Added
- **Exit button.** An **Exit** button at the right of the toolbar closes MetaLens: it stops the background
  process that reads and writes the metadata (with everything it started), cancels a download in progress and
  releases its memory and port. It waits while a save is in progress. (**File → Quit** does the same.)
- **Add a position.** The Batch dialog puts a latitude and longitude on the selected pictures, or looks up the
  position of each picture by its capture time along a GPX track (with a camera-clock offset and a maximum gap);
  pictures of formats that cannot hold a position are reported. GPS entries can now also be added by hand.
- **Legacy Office (DOC, XLS, PPT):** the document properties (author, company, manager, custom ones...) can be
  removed in place, without changing the size of the file; Undo restores it exactly.
- **Canon CR3 and Fujifilm RAF** raw files: EXIF, GPS and the preview picture metadata are read.
- **PDF:** the XMP metadata stream is now shown and can be removed as a whole (its edit history and identifiers
  were previously kept); **TIFF:** the IPTC record can be removed as a whole.
- **Other languages of XMP texts** (title, description...) are listed next to the main text (`xmp:dc:title@de`),
  read only. **Camera maker data:** the serial number, owner name, lens and similar values stored in Canon, Nikon
  and Sony camera notes are shown (`maker:*`, read only) and counted as device or identity data when preparing a
  file for sharing; removing the camera note removes them.
- **Search by common names.** The names used by the search box are also served by the sidecar (`GET /aliases`).
- **Canon CR3 and Fujifilm RAF** files now say why they are read only.
- **Operations on several files.** A *Batch* button in the file list works on the selected files: prepare them
  for sharing, shift their dates (minutes, hours or days, forwards or backwards), copy the metadata of the first
  file to the others, rename from metadata (template such as `{exif:DateTimeOriginal|%Y%m%d}_{name}`) and, for the
  folder, export the metadata of every file to CSV or JSON. Each action shows a preview first; every file is saved
  and can be undone on its own.
- **Prepare for sharing.** A new *Share* tab removes what a file reveals before it is sent to someone: choose a
  preset (location, personal data, everything shown) or individual categories, see exactly which fields will
  be removed and which cannot be, then apply it in one step that can be undone (`POST /sanitize`).
- **Editing and adding metadata in TIFF, DNG and RAW (TIFF-based), HEIC/HEIF/AVIF and MP4/MOV files.**
  EXIF entries and XMP properties can be changed or added (a longer value is stored at the end of the file and
  the entry points to it; nothing that exists is moved, the picture data is verified unchanged and every change
  can be undone). In videos the creation/modification dates, location, device, software and text entries can be
  changed or created, and XMP can be edited or created; a longer value is stored by growing the movie atom
  (the media data and its offsets are kept consistent). RAW support is experimental.
- **PNG and WebP can now be edited:** EXIF and XMP fields are written (WebP files gain the extended header
  they need), PNG text chunks can be removed, the picture data is verified unchanged on every save (and the
  save is refused otherwise) and every change can be undone.
- **Office documents (DOCX, XLSX, PPTX): application and custom properties** (company, manager, template,
  custom fields...) can now be removed, one by one or with *Prepare for sharing*, and the change can be undone.
- **OpenDocument and EPUB files can be edited:** texts, dates and custom fields can be rewritten or added, any
  field can be removed (an EPUB keeps its identifier, title and language) and the change can be undone; the rest
  of the package is copied unchanged and signed documents stay untouched.
- **Matroska and WebM (MKV, WEBM, MKA):** the file's own fields are now read (title, muxer and writing
  application, date, tags, attachments, tracks) instead of the generic reader, and the title, tags, dates and
  attachments can be removed or, for texts, rewritten when they fit (also with *Prepare for sharing*). Nothing
  is moved, the audio and video data is verified unchanged and every change can be undone byte for byte.
- **HEIC, HEIF and AVIF: removal of metadata.** EXIF, GPS and XMP can be removed in place (also with *Prepare
  for sharing*); the image items are verified unchanged and the change can be undone byte for byte.
- **TIFF, DNG and TIFF-based RAW files: removal of metadata.** Camera, owner, software, dates, GPS and the other
  EXIF entries (and XMP properties) can be removed without moving anything in the file: the removed values are
  zeroed, the picture data and the maker note stay valid and unchanged (verified on every save), and the change
  can be undone byte for byte. RAW support is marked experimental. Nothing can be added or edited in these files.
- **MP4, MOV and M4A: removal of structure and XMP.** Location, device, dates, text atoms and XMP of videos can
  be removed (also with *Prepare for sharing*). Nothing in the file is moved and the audio/video data is
  verified unchanged; the change can be undone byte for byte.
- **XMP data not shown** (edit history, document identifiers, derived-from...) is now listed as one field
  (`xmp:@hidden`) and is removed together with the other personal data by *Prepare for sharing*.
- **Privacy indicators.** Every field is classified by what it can reveal when the file is shared (location,
  identity, device, dates, software, thumbnail, free text). The metadata views show a badge on each sensitive
  field and a line summarizing what sharing the file would reveal. The API exposes `sensitivity` per field and
  `sensitivity_summary` per file.
- **Video and audio structure (MP4, MOV, M4A).** Brand, creation and modification dates, track list (type,
  language, size, rotation, codec, frame rate, sample rate, channels), QuickTime keys (including the location
  and device written by phones), text atoms and the XMP packet, all read-only (`qt:` fields).
- **HEIC, HEIF and AVIF** images: size, rotation, EXIF, GPS, XMP and ICC profile.
- **PNG:** XMP is now shown as regular `xmp:` fields; image header (bit depth, colour type, interlace), last
  modification time and ICC profile.
- **TIFF and DNG:** embedded XMP, IPTC and ICC profile.
- **JPEG:** JFIF header, comments, Multi-Picture index and ICC profile (read-only).
- **RAW:** Olympus ORF and Panasonic RW2/RWL files are read, as well as more TIFF-based RAW extensions.
- **OpenDocument (ODT, ODS, ODP, ODG) and EPUB** metadata (read-only).
- **PDF:** version and linearization are shown.
- **Audio:** MPEG layer/version/channel mode/bitrate mode/encoder, FLAC stream details, encoder vendor of
  Vorbis files; pictures and general objects show their type and description.
- **Files without an extension** are recognized from their content and handled like their format (a JPEG
  named `photo` can now be read and edited like a `.jpg`).

### Security
- The Batch operations (prepare for sharing, shift dates, copy tags, add a position) no longer return the text of
  an internal error for a file that failed: each failed file carries its structured `errors` list only (the
  `detail` field of those results is gone).
- GitHub Actions: the package smoke-test jobs now run with read-only repository permissions.
- Development dependency `minimatch` (used by the packaging tools) updated to 11.0.4 where the packager uses it.

### Changed
- The About window is wider (and shows longer release notes), so it no longer looks narrow and tall when an update is available.
- Keys: `png:XML:com.adobe.xmp` is replaced by the `xmp:` fields it contains; PNG text in several languages
  is `png:<keyword>@<language>` instead of `png:<keyword>#2`; files without an extension use their format's
  keys (e.g. `exif:*`) instead of `hachoir:*`; MKV and WebM files use `mkv:*` keys instead of `hachoir:*`.
- The temporary copy used while saving now has the same name as the file (inside the private temporary folder).
- A tag editor that cannot open a movie shows its structure read-only instead of reporting a read error.
- An Exif 3.0 UTF-8 text tag no longer makes the whole EXIF block non-rewritable.
- Code quality: circular imports between the image and HEIC handlers removed, unused code and empty error
  handlers cleaned up, a few tests strengthened (they now compare the restored bytes after Undo).

---

## [0.4.1] — 2026-11-03

This release contains no change to the application itself: it hardens the build and release pipeline
(the program is the same as 0.4.0).

### CI/CD
- `test-python-windows` now gates the beta (it is in the `needs` of `get-version-beta`).
- The stable pipeline runs no tests, so `find-latest-beta` now also checks that `main` has the same
  code as the matching beta (only documentation may differ) and stops the release otherwise.
- New smoke test of the packages (`scripts/smoke_sidecar.sh`, `.github/workflows/smoke-packages.yml`): the
  `.deb`, `.rpm` and `.tar.gz` are installed on Ubuntu 24.04 and 26.04, Debian 13, Rocky Linux 9 and 10 and
  current Fedora, and the installed sidecar must start, require its token, read sample files of every format
  family and complete a write + undo round trip (the app's shared libraries must also resolve). The packaged
  Windows sidecar is exercised the same way. It gates both the beta and the stable release: nothing is
  published if a package is broken. The stable rebuilds its packages and tests those.

### Documentation
- macOS: extended attributes stay read-only (stated in the requirements guide).

---

## [0.4.0] — 2026-11-02

### Security
- API responses no longer contain the raw text of an exception (which could carry paths or library
  internals): warnings and Undo notices use a short fixed description (`describe_error`, e.g. "permission
  denied"); the full detail goes to the local log only.
- Deleting GPS (or any EXIF field) from a JPEG that contained a second, duplicated APP1 Exif segment
  left the old copy, GPS coordinates included, in the file. EXIF is now rewritten in place in the first
  Exif segment and duplicates are removed (with a warning), so no byte of the deleted data remains.
- Digitally signed PDFs (`/SigFlags`, a signed `/FT /Sig` field, `/Perms`) were rewritten silently,
  invalidating the signature. They are now read-only, with the reason shown, like encrypted PDFs and
  signed Office packages.

### Added
- **Folder tree navigation.** The Home bookmark now expands the tree along the whole path (drive → … → Home),
  selects the folder and scrolls it into view. Right-clicking a folder opens a menu: *Expand* / *Collapse*
  (that folder only), *Expand all* (every folder of the tree; folders not yet loaded are read down to 3
  levels from the drive root) and *Collapse all*.
- **Update check.** *Help → Check for Updates…* and *About → Check for updates* look up the latest
  release on GitHub. A stable build is only offered newer stable releases; a beta build is also
  offered newer betas and the stable release of its version, and the dialog says which kind it is.
  The release notes are shown, with **Release page**, **Ignore this version** / **Stop ignoring**
  and, on Windows installed builds, **Download & install**: the installer is downloaded to a
  temporary folder, verified against the size and SHA-256 digest published by GitHub (a mismatch
  discards it), then started while MetaLens closes. The download can be cancelled. On Linux only
  the release page is offered.
- The check never runs on its own by default: a **Check for updates automatically at startup**
  option (off by default) is stored in `settings.json` in the app data folder. When on, a new
  version shows an **Update vX.Y.Z** button in the toolbar; a failed startup check stays silent.
  All requests are made by the Electron main process, which only talks to the
  `overwrite00/MetaLens` releases and never accepts URLs from the renderer.
- The About dialog links to the project repository on GitHub, and can be closed with Esc.
- **XMP and IPTC for JPEG**, read and written: XMP (`xmp:<prefix>:<property>`, e.g. `xmp:dc:title`,
  `xmp:dc:subject`, `xmp:photoshop:City`; language alternatives and Bag/Seq lists) and IPTC-IIM in the
  Photoshop APP13 segment (`iptc:Keywords`, `iptc:By-line`, `iptc:Caption-Abstract`, ...; repeatable
  datasets as lists, written as UTF-8 with the `ESC % G` marker). Everything not edited (other XMP
  properties, other 8BIM resources and IIM datasets) is preserved. Extended XMP and legacy IPTC
  character sets are read-only. XMP is also read from WebP.
- **IPTC and XMP stay in step**: editing or deleting an IPTC dataset also updates its XMP twin already in the file
  (and the other way round) in the same verified transaction, with one Undo; nothing is created on the other
  side and a value the twin cannot store is skipped with a note in `warnings`.
- **Byte-identical Undo**: the journal also keeps the original bytes of the region a save changed, so undoing a
  save gives back the very same file (FLAC padding, the MP4 `meta` atom, XMP/`core.xml` order included); if the
  region was changed by a later save, the Undo falls back to restoring the values.
- **Undo chains**: a save that set the modification time no longer makes its Undo fail after later saves (any
  rewrite moves the mtime; only a change by another program is still refused with 409); saving a tag value
  that is already stored leaves MP3/FLAC/WAV/OGG/M4A/WMA files untouched; an I/O error during the byte patch
  falls back to restoring the values instead of leaving a damaged file.
- **Safer sync and verification**: the IPTC digest is refreshed only when every IPTC/XMP pair in the file agrees;
  read-only fields that are not derived from the file are now checked after a save too; an XMP twin that does not
  fit its segment is skipped with a note instead of failing the save; a byte patch no longer pushes other Undo
  entries out of the journal.
- **Safer mirrored deletes**: deleting an IPTC dataset no longer removes the XMP twin when it holds other
  language alternatives (e.g. a German title next to the default one): the twin is kept and the response says so.
  Files read by the generic reader (unknown types) now explain why their format metadata is read-only.
  A file that changes while the Undo patch is prepared falls back to the value-level Undo instead of failing.
- **Exact Undo on the server**: `/write` and `/delete` return an `undo_token`; the new `POST /undo`
  restores the original bytes of every touched field (pictures, cover art, MakerNote and multi-valued
  fields included) in one verified transaction. It is refused (409) if the file or the fields changed
  meanwhile, and answers 410 for unknown or evicted tokens. The journal is in memory only (50 entries,
  64 MiB) and is lost when the app closes. The file's modification time is not restored implicitly.
- `/write` accepts an optional `delete` list, so edits and deletions are one atomic save.
- **Adding fields** in the editor (*Add field*) from the server's `addable_fields`: e.g. EXIF/XMP/IPTC
  fields on a JPEG, ID3 tags on untagged MP3/WAV/AIFF, Vorbis comments on untagged FLAC/Ogg, a title on
  an MP4/MOV without tags, PDF and Office core properties.
- **Typed editor**: numbers, checkboxes, dropdowns, exact rationals, list editor for multi-valued
  fields, fixed-size pairs (track/disc), date-time with UTC offset; binary fields can only be deleted.
  Notices show why the format is read-only, read errors and warnings.
- Records now expose `format_supports_write`, `format_supports_delete`, `read_only_reason`,
  `warnings` and `addable_fields`; fields expose `multi`, `length`, `binary` and always `choices`.
- New read-only metadata: Office `docProps/app.xml` (`office:app.*`) and `docProps/custom.xml`
  (`office:custom.*`); OLE `DocumentSummaryInformation` (company, manager, category, ...) and
  user-defined properties; PNG `eXIf` and WebP EXIF; GIF comment; `pdf:signed`.
- The PDF XMP packet is kept in sync with the edited document-info entries (title, author, subject,
  keywords, creator tool, producer, dates); the rest of the packet is preserved.
- Unknown extensions and files without extension are read by hachoir from their content (e.g. a WAV
  renamed `.bin` or a JPEG without extension).

### Changed
- Test-only packages (pytest, python-docx, openpyxl, python-pptx, pywin32) moved to `python/requirements-dev.txt`;
  `python/requirements.txt` is the sidecar's runtime set. The sidecar build no longer bundles python-docx, openpyxl
  or python-pptx (it reads Office packages with `zipfile`/`ElementTree`; verified by running the sidecar in an
  environment with only the runtime requirements).
- `file_busy` and `file_not_found` are `ErrorCode` constants like the other error codes.
- `/write` and `/delete` responses carry `undo_unavailable`; `/diff` ignores `fs:atime` and `fs:ctime`.
- Version bumped to 0.4.0 (new feature). The fixes below, previously tracked as 0.3.6 betas, ship
  in 0.4.0; there is no 0.3.6 stable release.
- Privacy statements (README, SECURITY, requirements) now say "offline by default" instead of
  "no network calls": the update check is the only network access and is user-initiated or opt-in.
- **API error body**: every error, authentication included, is now
  `{"ok": false, "errors": [{"code", "key", "message"}], "detail": "<summary>"}` with stable codes;
  all validation problems of a request are reported together, one per key, before the file is touched.
  A value-related library error is a 422, never a 500.
- A file that cannot be written (read-only attribute, permissions) now returns **403** `not_writable`
  instead of 409; 409 is reserved for concurrent modification, 410 for expired Undo tokens.
- `/hash` with no algorithm (`algorithms=`) returns 400.
- `/diff` compares the same record as `/read`, filesystem layer included, and binary values by SHA-256.
- **Values are typed and canonical** (`python/core/values.py`): multi-valued tags are JSON lists
  instead of strings joined with `; `, numbers are numbers, booleans are booleans, rationals keep their
  exact `n/d` form, dates are ISO 8601 (`datetime` with UTC offset, `localdatetime` for EXIF), binaries
  are `{size, sha256, mime}` descriptors. `img:dpi` is a `[x, y]` number pair (was `"72 x 72"`),
  `fs:win_attrs` a list of flags, hachoir values typed (durations in seconds, dates as ISO).
- **Changed keys** (keys are not stored anywhere, but scripts using the API must adapt): `.m4a`/`.m4b`
  tags use `mp4:<atom>` like MP4/MOV (were `tag:<atom>`); hachoir fields are
  `hachoir:<group index>:<item key>` (were derived from the label, and could collide); the MP4 bitrate
  is `audio:bitrate` of the first audio track (`video:bitrate` removed); ID3 URL frames are grouped by
  FrameID (`tag:WOAR`), PRIV frames keyed by owner, never by value.
- The filesystem handler is now a layer added to every record, no longer a primary handler: `/list`
  reports `hachoir` for files with no dedicated handler.
- Only `fs:mtime` is writable at the filesystem level (now with UTC offset required, exact to the
  microsecond and verified); extended attributes are writable only in the Linux `user.` namespace with
  UTF-8 values (non-UTF-8 values are binary, other namespaces and macOS read-only).
- Every save runs in one transaction: validation, changes on a private copy, read-back verification
  (a library that drops or alters anything makes the save fail with 422 and leaves the file intact),
  then replace. The file was previously copied twice for API writes.
- Office dates without UTC offset are refused (422) instead of being treated as UTC.

### Fixed
- **A save that changes nothing no longer replaces the file.** Writing the values a file already has used to swap in
  an identical copy, which detached hard links and changed the file id. The transaction is now discarded instead.
- **Editing IPTC no longer makes other apps prefer a stale XMP.** The Photoshop IPTC digest (0x0425) tells MWG-aware
  readers that the XMP is in sync with the IPTC block and wins over it. It is now refreshed only when the XMP is
  written in the same save (or none exists); otherwise the old digest stays and the edited IPTC takes precedence.
- **Undo no longer reports a false conflict** when another program inserted or removed a neighbouring XMP property or
  IPTC dataset after the save: the position of a value is a restore hint, not part of what is compared.
- **Integers beyond 2^53** (MP4 `plID`, ASF QWORD) are shown exactly and can be edited: the renderer keeps them as
  decimal strings and the sidecar parses them exactly.
- A saved change's server warnings (e.g. a file owner that could not be restored) are shown in the editor and after
  an Undo; a transient `503 file_busy` during Undo keeps the Undo entry so it can be retried.
- An internal `TypeError` inside the tag codecs is reported as 500 instead of a validation error.
- **Windows: writes no longer drop the folder's inherited permissions.** Every save used to leave the file with
  only the explicit ACEs plus SYSTEM/Administrators/owner, so other accounts (Users, a media server's account) lost
  access. The effective DACL (inheritance and protection flags included) is now identical before and after.
- **Windows: the Archive attribute is set after a modification**, as for any other write (backup tools relying on
  it see the change).
- **Windows: reads and writes that overlap another program's access no longer fail with 500.** Transient sharing
  violations are retried briefly; a file that stays locked answers 503 `file_busy` (404 if it vanished).
- **Multi-picture JPEG (MPO/MPF) files stay valid** when EXIF, XMP or IPTC are edited: the MP index offsets are
  recomputed, and edits that cannot be done safely leave the file read-only instead of corrupting the second image.
- **Malformed EXIF can no longer make `/read` or `/diff` fail with 500.** A broken IFD1 thumbnail pointer (count 0,
  wrong or unknown type), also inside PNG eXIf chunks, now yields a read-only EXIF with a warning.
- JPEGs with stray bytes between segments are read leniently (EXIF/XMP/IPTC visible, writing disabled) instead of
  showing no EXIF at all.
- **Saving an EXIF field without changing it no longer rewrites the file** (no MakerNote shift, no mtime change, no
  undo entry), and Undo of an EXIF edit restores the original block layout, so a MakerNote with absolute offsets
  resolves again.
- Undo of an IPTC edit removes the UTF-8 marker added by the write; XMP edits reuse the packet padding instead of
  failing near 64 KB; an empty `dc:subject` bag can be filled.
- Undo of a deleted Vorbis/ASF entry puts it back at its original position; Undo of a tag added to a WAV/AIFF file
  without tags removes the empty ID3 chunk; ID3 timestamps are validated against real calendar ranges.
- A saved change that exceeds the Undo budget (e.g. deleting a 70 MB cover) is reported by the server
  (`undo_unavailable`) and shown in the editor instead of looking like a plain "Saved".
- `fs:mtime` is read-only on files with the READONLY attribute (the write was refused anyway); PDFs with very large
  streams answer 422 instead of 500; internal `TypeError`s are no longer reported as validation errors.
- Closing the app no longer throws in the menu-listener cleanup if `window.electronAPI` is gone.
- Documentation said the About dialog reads the version from the sidecar's `/health`; it shows the
  packaged app version (`app.getVersion()`, including the beta suffix). Corrected in the guides.
- The folder panel **Refresh** button no longer collapses the tree and drops the current
  folder. It now re-reads the drive list and every expanded folder (keeping expansion and
  selection), and reloads the file list of the selected folder, keeping the still-existing file
  selection. If the selected folder was deleted or renamed, the selection moves to the nearest
  existing parent folder; folders that are listed but temporarily unreadable keep their state.
- JPEG photos straight from a camera (EXIF resolution stored as rationals) could not be edited at all:
  reading the DPI failed and blocked every write, delete and Undo (also for any JPEG after its first
  MetaLens edit). TIFF/JPEG DPI is now read correctly.
- Editing EXIF no longer drops the JFIF APP0 segment; only the touched segment changes, every other
  segment and the image data stay byte-identical. Unknown EXIF tags survive a rewrite.
- EXIF rationals and pairs were altered on save (`1234/100` became `617/50`, `0/0` became `0/1`,
  SubjectArea shown as text); they now round-trip exactly. Invalid EXIF dates (`garbage`) are refused,
  oversized text gets a 422 instead of a broken segment, Latin-1 EXIF text is shown without U+FFFD and
  restored byte for byte, UserComment and XP tags are decoded as text, `UNDEFINED` values such as the
  MakerNote are shown as binary (read-only, deletable).
- Multi-valued audio tags (several artists or genres in ID3 or Vorbis comments) were joined into one
  string and saved back as a single value; they are lists now.
- ID3 lyrics (`USLT`) showed only the first character; the whole text is shown and edited.
- Binary and structured frames (APIC, GEOB, PRIV, POPM, PCNT, SYLT, WM/Picture, APE binaries, FLAC
  pictures) were shown as editable text and an Undo wrote a string in place of the picture; they are
  read-only descriptors, deletable and restored exactly. ASF integers and booleans keep their type.
- Text that does not fit an ID3 frame's Latin-1 encoding caused a 500; the frame is upgraded to UTF-8
  (v2.4) or UTF-16 (v2.3). Saving an ID3v2.3 file no longer converts it to v2.4.
- AAC files claimed to be writable and failed on save; they are read-only.
- MP4: track/disc pairs (`trkn`, `disk`), BPM (`tmpo`), compilation (`cpil` stayed true when set to
  false), cover art (`covr`) and freeform atoms (UTF-8 values editable, others binary) are handled with
  their real types.
- Legacy Office (OLE) text is decoded with the file's codepage (UTF-16 and UTF-8 included), total
  editing time is a duration instead of a bogus date, the thumbnail is binary, malformed properties no
  longer hide the others.
- hachoir fields with the same label (e.g. the duration of two streams) overwrote each other.
- Filesystem timestamps before 1970 failed on Windows and hid every filesystem field; each field is
  now read on its own and a failure becomes a warning.
- Hidden (or system) files on Windows could not be edited (the temporary copy inherited the attribute); they are
  written and stay hidden.
- PDF: `null` or invalid dates are refused, `/Trapped` keeps its name type instead of becoming text,
  `pdf:encrypted` has the `bool` type.
- **Undo** writes back the exact original bytes instead of re-sending the displayed values (which lost
  binaries, multi-valued fields and legacy encodings); deleting several fields and undoing restores all
  of them. A failing Undo entry no longer blocks the stack: entries that can no longer be undone (file
  changed: 409, expired: 410) are removed with a message, other errors can be retried.
- **Ctrl+Z** inside a text field undoes the typing instead of undoing the last save of the file.
- Error messages in the UI no longer show `[object Object]`; lists and binary values are shown the
  same way in the table, the diff and the CSV export, and two different binaries of the same size are
  no longer reported as identical.

### Tests
- Synthetic samples generated at runtime for every supported format (`python/tests/factories/`, 57
  samples, no binaries in the repository) and a generic contract test run on each of them (unique
  keys, coherent types, idempotent writes, round-trip of new values, exact Undo of edits, deletions
  and bulk deletions, read-only fields refused, error body shape).
- New suites for values, models, API contract, Undo, Windows atomic writes, and each handler
  (image/XMP/IPTC/segment writer, audio codecs, MP4, PDF, Office, OLE, hachoir, filesystem); React
  tests for value rendering, the typed editor and token-based Undo.
- Python suite: 1364 passed, 14 skipped on Windows (platform-specific tests are skipped on the
  other platforms).

### Dependencies
- Python: fastapi 0.141.1 → 0.162.0, pypdf 6.21.2 → 6.21.4, pytest 9.1.1 → 9.2.0,
  pytest-asyncio 1.4.0 → 1.4.1.
- Frontend: react and react-dom 19.3.0 → 19.3.1, lucide-react → 1.65.0, @vitejs/plugin-react
  6.1.1 → 6.1.2. Electron: 44.9.3 → 45.1.0.
- GitHub Actions: github/codeql-action 4.38.2 → 4.39.1.
- Tests: with pytest 9.2 `monkeypatch.setattr` on Starlette's `app.state` removes the attribute at
  teardown; `python/tests/conftest.py` now restores the sidecar token with an autouse fixture.

### CI/CD
- Test jobs install `python/requirements-dev.txt`; the PyInstaller build jobs install only the runtime
  `python/requirements.txt` and no longer pass `--hidden-import` for python-docx, openpyxl and python-pptx.
- Prepare the release pipeline for GitHub moving `ubuntu-latest` to Ubuntu 26.04 (rollout
  2026-10-19 → 2026-11-19). The PyInstaller sidecar embeds the glibc of the build machine: built on
  `ubuntu-24.04` it needs glibc 2.38 and did not start on Debian 12 or Ubuntu 22.04.
- The Linux sidecar is now built once in a `rockylinux:9` container (glibc 2.34) and reused by the
  `.deb`, `.tar.gz` and `.rpm` jobs, so a single set of Linux packages runs on Ubuntu 22.04+,
  Debian 12+, Fedora and RHEL 9/10. Python 3.13 in the container comes from `uv`.
- The `.rpm` is built in that same container (rpm 4.16): on Ubuntu 26.04 RPM 6 breaks
  `electron-installer-redhat` 4.0.0 and emits RPM v6 packages. The `.deb` and `.tar.gz` keep using
  `ubuntu-24.04`.
- Linux asset names: `metalens_<version>_amd64.deb`, `metalens-<version>-1.x86_64.rpm`,
  `MetaLens-<version>-linux-x64.tar.gz`.
- The Python test suite also runs on `windows-latest` (job `test-python-windows`), where the atomic
  replace, file attributes, NTFS streams/DACLs and pre-1970 timestamps behave differently. It does not
  gate the beta and stable packaging jobs.

### Documentation
- New *Updates* section in the usage guide; privacy and security pages describe the update check.
- Installation and requirements guides describe the Linux packages, the glibc 2.34 baseline and
  the glibc troubleshooting case; `CONTRIBUTING.md` documents how the Linux jobs are split.
- The README, usage guide, API reference and security pages describe what the application actually
  does: formats and fields that are really writable, the error body and status codes, `/undo`, the
  value model and a table of key namespaces; claims that were not true were removed (e.g. "blocks
  traversal", libraries used only by tests, `/health` without `app`, the Windows installer name,
  Node.js 20). `CONTRIBUTING.md` explains samples and the contract test for new handlers and no longer
  suggests `pip freeze > requirements.txt`.

---

## [0.3.5] — 2026-10-27

### Security
- Update Pillow to 13.0.0, pypdf to 6.21.2, Vite to 8.3.5 and Electron to 44.9.3;
  refresh vulnerable Undici and source-map-js transitive dependencies.
- Authenticate every sidecar API operation with a random session token passed by Electron;
  restrict browser origins, IPC senders, navigation, popups and renderer permissions.
- Enable the Electron renderer sandbox and a Content Security Policy in production and development.
- Recognize browser-tolerated inline-script closing tags while calculating development CSP hashes.
- Create private, unpredictable temporary workspaces for file updates and reject concurrent changes.

### Fixed
- Preserve unrelated PDF metadata and Office package parts, including macros, when editing properties.
  Encrypted PDFs and digitally signed Office packages are read-only to protect their integrity.
- Make audio/video changes atomic; validate metadata keys and values on the server and route filesystem
  fields correctly, including mixed operations that must roll back together on failure.
- Report image editing capabilities accurately: JPEG EXIF fields are editable; other image metadata
  is read-only until a safe writer is available. Filesystem properties remain available separately.
- Restore original values after edits and deletions with Undo; retain failed undo operations and
  serialize saves with restores. Ignore obsolete file, folder, diff and hash responses.
- Compare metadata without discarding case or whitespace differences; protect CSV exports against
  spreadsheet formulas, release download URLs and report clipboard failures accurately.
- Verify authenticated sidecar health during startup and skip normal startup during Squirrel events.

### Tests
- Add backend, Electron and React regression tests for these failure cases, including CSP script-tag
  parsing; run the React suite in CI.

---

## [0.3.4] — 2026-10-05

### Security
- Resolved the two open Dependabot alerts on `extract-zip` ≤ 2.0.1 (GHSA-7pqw-9j4j-h8q3,
  GHSA-jmr9-qjv8-65gv — no upstream patch exists) by upgrading Electron Forge to 8.x: its packager
  (`@electron/packager` 20) replaced `extract-zip` with `@electron-internal/extract-zip`.
  `npm audit` in `electron/`: 24 high-severity findings → 0.
- Removed the `overrides` block from `electron/package.json` (`@electron/rebuild`, `tmp`,
  `brace-expansion`): it only worked around the Forge 7 dependency tree. `tmp`, `tar` and
  `@electron/rebuild` now resolve to safe versions naturally, and the old `brace-expansion` pin
  (5.0.8) had itself become vulnerable (fixed in 5.0.12) while also being forced onto
  `minimatch@3`, which expects the 1.x API.

### Fixed
- Closing the packaged app no longer leaves an orphaned `metalens-sidecar` process running (and
  its localhost port open). The sidecar is a PyInstaller `--onefile` binary: a bootstrap process
  that runs the real server as a child, and `kill()` only terminated the bootstrap. Shutdown now
  terminates the whole process tree (`taskkill /T` on Windows, a signal to the process group on
  Linux/macOS) via `electron/process-tree.js`. Verified on the packaged Windows app: 6 processes
  while running → 0 after closing, and the port stops answering.

### Dependencies
- @electron-forge/cli and maker-deb / maker-rpm / maker-squirrel / maker-zip (dev): 7.11.2 → 8.0.1
  (major; requires Node.js ≥ 22.13, pulls in `electron-installer-debian` / `-redhat` 4.0.0)
  - Linux packages were built on GitHub Actions (Ubuntu) with Node 22 and 24 and diffed against the
    Forge 7 baseline: same file names and identical file lists in the `.deb` and `.rpm`, and the
    `.deb` keeps its `~beta` version convention.
  - `electron-installer-debian` 4.0.0 builds the `.deb` with `dpkg-deb --root-owner-group` (no
    fakeroot) and xz compression (~3% smaller), and both installers refresh the default package
    dependencies for modern distros: the `.deb` now depends on `libsecret-1-0` and `gvfs`,
    recommends `libasound2t64` (Ubuntu 24.04) and suggests `gnome-keyring`; the `.rpm` now requires
    `libsecret` and `(libdrm or libdrm2)` (openSUSE).
  - Windows: `electron-forge make` verified with Node 22 and 24; the installer's internal version
    (file name, `RELEASES`, `.nuspec`) is consistent and the packaged app starts, serves the
    sidecar API and reads/writes a real PDF.
- pypdf: 6.18.1 → 6.19.0
- uvicorn: 0.53.0 → 0.54.0
- lucide-react: 1.46.0 → 1.48.0
- vite (dev): 8.3.0 → 8.3.1
- electron (dev): 44.3.0 → 44.4.5
- Verified at runtime with the pinned versions: fresh Python 3.13 venv + live sidecar smoke test on
  `/health`, `/read`, `/write`, `/delete` and an invalid path with a real PDF (pypdf 6.19.0,
  uvicorn 0.54.0); frontend build, `verify-icons` (all 34 used icons present) and browser render
  with no console errors, on both the production build and the vite dev server (lucide-react
  1.48.0, vite 8.3.1); a real Electron dev run (sidecar spawn, window load, clean shutdown, no
  errors) (electron 44.4.5). Combined check on the final `develop`: full suite 51 passed / 1 skipped.

### CI/CD
- Dependabot `schedule.interval` switched from `weekly` to `monthly` across all 4 ecosystems
  (pip, electron npm, frontend npm, github-actions). Security-update PRs are unaffected —
  Dependabot opens those immediately on CVE discovery regardless of `schedule.interval`.
- `github/codeql-action` bumped 4.38.0 → 4.38.2.
- GitHub Release notes are now the `CHANGELOG.md` section of the released version instead of
  GitHub's auto-generated list of PR titles (which for a release PR only showed "Release X.Y.Z" and
  was repeated twice in the v0.3.3 body). `scripts/changelog_notes.py` extracts the `## [X.Y.Z]`
  section (without the Roadmap) and `release-stable` / `release-beta` publish it with
  `body_path`, followed by a "Full Changelog" compare link. The stable pipeline fails in
  `get-version`, before any build, when the version has no non-empty section; a beta falls back to
  `[Unreleased]` and then to a short generic text so it never fails because of the notes. 11 tests
  cover the extraction, the CLI and the integrity of the real changelog (suite: 62 passed / 1
  skipped).
- CI moved from Node 22 to Node 24 LTS (`actions/setup-node`, all jobs). Node 22 enters
  maintenance-only and reaches end of life in April 2027; Electron Forge 7 could not complete
  packaging under Node 24, Forge 8 can. Minimum supported Node.js for building from source stays
  22.13+. `electron-winstaller` updated 5.4.0 → 5.4.4 (within the existing range): 5.4.1 fixed a
  call to `fs.existsSync(undefined)` that raised a `DEP0187` deprecation warning on Node 24 while
  creating the Squirrel installer.
- `test-electron` now runs the Electron unit tests (`npm test` in `electron/`, `node --test`),
  starting with the process-tree shutdown test. It fails if the old `kill()` behavior returns.
- Bumped `VERSION` to `0.3.4` on `develop` right after the `0.3.3` stable promotion, so that
  further pushes to `develop` (even CI/config-only ones) build a new `0.3.4-beta.N` instead of
  re-publishing orphan prereleases under the already-shipped `0.3.3`.

---

## [0.3.3] — 2026-09-19

### CI/CD
- `release-beta` and `release-stable` now pass `previous_tag` to `softprops/action-gh-release`, so
  the auto-generated release notes compare against a known base (the previous release for betas,
  the last stable release for stables) instead of a base GitHub guesses. The guess was unreliable:
  `v0.2.10` and `v0.3.2` were compared against `v0.2.0` and listed dozens of unrelated, older PRs.
- The published `v0.3.2` release notes were regenerated against `v0.3.1` (8 PRs instead of ~50).

---

## [0.3.2] — 2026-09-19

### Dependencies
- hachoir: 3.3.0 → 3.4.0
- uvicorn: 0.52.4 → 0.53.0
- react / react-dom: 19.2.8 → 19.3.0
- lucide-react: 1.45.0 → 1.46.0
- Testing: added 4 tests for the previously untested hachoir fallback (`HachoirHandler`, video `_read_hachoir`) — 51 passed / 1 skipped
- Verified at runtime with the pinned versions (hachoir 3.4.0, uvicorn 0.53.0, react 19.3.0): live sidecar smoke test on `/health`, `/list`, `/read`, `/hash`, `/diff`, and UI render + About dialog + tab switching with no console errors
- Verified: frontend build, `verify-icons` (34 icons OK)

### Fixed
- `AboutDialog` no longer crashes the whole page when `window.electronAPI` is undefined (e.g. the renderer opened outside Electron); it now shows "?" as the version, consistent with the guard already in `App.jsx`. No behavior change inside Electron.

### CI/CD
- Reverted a same-day `release-stable` change that made it download the matching beta's release
  assets and strip the `-beta.N` suffix from filenames instead of rebuilding. That approach is
  broken for packaged installers: the beta build runs `npm version <beta>` before packaging, and
  Electron Forge's Squirrel maker bakes that version string deep into the package (the `.nupkg`
  name, the `RELEASES` file, `Update.exe` metadata) — not just the outer filename. Renaming the
  `.exe` afterward leaves the internal package version mismatched with the filename, which made
  the Windows installer hang at "Installing" and never launch (`.deb`/`.rpm` package metadata is
  equally affected). `release-stable` rebuilds from `main` with correct stable version metadata
  again, as it has since `0.2.8` — see that entry below for the original fix this regressed.

---

## [0.3.1] — 2026-09-16

### CI/CD
- Fixed `build.yml`: added a `pull_request` trigger targeting `develop` so the required status
  checks (`test-python`, `test-frontend`, `test-electron`) can actually run on PRs. Previously the
  workflow only triggered on `push`, so those checks could never complete and every PR into
  `develop` was permanently blocked by the branch ruleset.
- Updated the `develop` branch ruleset to drop the obsolete `test-python (3.11)` / `(3.12)`
  required contexts — the CI matrix was already reduced to 3.13 only.
- Disabled Dependabot's automatic security updates for the repo: those always ignore
  `target-branch` and land directly on `main`, bypassing the develop-first workflow. Security
  fixes now arrive only through the weekly version-update scans targeting `develop`.

### Dependencies
- github/codeql-action: 4.37.4 → 4.38.0
- lucide-react: 1.27.0 → 1.45.0
- electron: 43.2.0 → 44.3.0
- softprops/action-gh-release: 3.0.2 → 3.0.3
- @vitejs/plugin-react: 6.0.4 → 6.1.1
- vite: 8.1.5 → 8.3.0
- uvicorn: 0.51.0 → 0.52.4
- fastapi: 0.140.8 → 0.141.1

### Security
- undici (electron, transitive via `@electron/get`): 7.28.0 → 7.29.1 — fixes
  [GHSA-4cwx-7wf7-3272](https://github.com/nodejs/undici/security/advisories/GHSA-4cwx-7wf7-3272)
  (high severity cache-poisoning) plus a medium-severity advisory. Lockfile-only catch-up
  mirroring the fix Dependabot had already applied directly to `main`.
- @xmldom/xmldom: 0.8.13 → 0.8.15 — fixes several ReDoS/quadratic-memory parsing advisories.
- browserslist: 4.28.2 → 4.29.0, baseline-browser-mapping: 2.10.37 → 2.11.24,
  fast-uri: 3.1.4 → 3.1.8 — grouped security update, lockfile-only catch-up mirroring `main`.
- postcss (frontend, transitive via `vite`): 8.5.20 → 8.5.28 — fixes
  [GHSA-fxqj-rqcc-2cmp](https://github.com/postcss/postcss/security/advisories/GHSA-fxqj-rqcc-2cmp)
  (arbitrary `.map` file read via attacker-controlled `sourceMappingURL`).
- pypdf: 6.14.2 → 6.16.1 → 6.18.1 — fixes 3 GHSA advisories (infinite loop / long-runtime /
  high-memory usage on malformed PDF input).

### Quality
- All tests passing: 47 passed, 1 skipped (verified locally after every dependency bump)
- Frontend build and icon-resolution check verified after the Vite / `@vitejs/plugin-react` /
  lucide-react bumps
- Python sidecar smoke-tested end-to-end (`uvicorn`/`fastapi` live; `/health` and `/read`
  verified against a real file) after the dependency bumps
- Frontend UI smoke-tested in-browser against the running sidecar after the Vite 8.3 bump — no
  console errors

---

## [0.3.0] — 2026-08-03

### Changed
- **Dropped support for Python 3.11 and 3.12** — MetaLens now targets **Python 3.13 only**.
  The `test-python` CI matrix runs on 3.13 alone and every build/package job pins the
  interpreter used for the PyInstaller sidecar to 3.13. Building from source now requires
  Python 3.13; the shipped binaries are unaffected since the sidecar is bundled.
- Documentation (`README.md`, `CONTRIBUTING.md`, `docs/REQUIREMENTS.md`,
  `docs/INSTALLATION.md`, `python/requirements.txt`) updated to state Python 3.13 only.

### Fixed
- About dialog now shows the packaged Electron app version (`app.getVersion()`) instead of the
  Python sidecar's `/health` version. The sidecar's version never carried the `-beta.N` suffix
  CI applies only to `electron/package.json`, so beta builds previously showed the base version
  (e.g. `0.3.0`) instead of the actual installed build (e.g. `0.3.0-beta.1`).

### CI/CD
- github/codeql-action: 4.37.3 → 4.37.4

### Quality
- All tests passing: 47 passed, 1 skipped
- Frontend build verified after the version-fetch change in the About dialog

---

## [0.2.10] — 2026-08-03

### Dependencies
- fastapi: 0.140.0 → 0.140.8 (bug fixes)
- lucide-react: 1.26.0 → 1.27.0 (new icons, upstream icon fixes)

### CI/CD
- actions/checkout: 6 → 7
- actions/setup-node: 6 → 7
- actions/setup-python: 6 → 7
- actions/cache: 4 → 6
- github/codeql-action: 4 → 4.37.3
- Pinned `softprops/action-gh-release@v3` to its commit SHA, resolving CodeQL alerts #62/#63
  (`actions/unpinned-tag`) for supply-chain integrity

### Testing
- Added `frontend/scripts/verify-lucide-icons.mjs`, run via `npm run verify-icons` in the
  `test-frontend` CI job — checks every lucide-react icon imported in `src/` still resolves
  after a version bump, since a renamed/removed icon fails silently at runtime rather than at
  build time

### Quality
- All tests passing: 47 passed, 1 skipped
- Frontend build and icon-resolution check verified with updated dependencies
- No regressions

---

## [0.2.9] — 2026-07-25

### Dependencies
- fastapi: 0.139.2 → 0.140.0

### Quality
- Aligns `main` with the FastAPI version already validated on `develop`, while keeping the
  changelog stable-only across branches.

---

## [0.2.8] — 2026-07-25

### Fixed
- Stable releases now rebuild Windows and Linux packages from `main` with stable version metadata,
  instead of republishing beta-built binaries with renamed filenames.

### Quality
- Stable release workflow verifies that generated artifacts do not contain beta suffixes in their
  filenames.

---

## [0.2.7] — 2026-07-25

### Security
- Resolved Electron Forge toolchain audit findings by overriding vulnerable transitive build dependencies:
  `@electron/rebuild` 3.7.2 → 4.2.0, `tar` 6.2.1 → 7.5.22,
  `tmp` 0.0.33 → 0.2.7, and `brace-expansion` 1.1.14/2.1.0 → 5.0.8.

### Dependencies
- fastapi: 0.139.2 → 0.140.0

### Quality
- Electron dependency audit verified with 0 vulnerabilities.
- Electron Forge packaging verified on Windows.
- All Python tests passing: 47 passed, 1 skipped.
- Frontend production build verified.

---

## [0.2.5] — 2026-07-25

### Security
- Updated transitive Electron tooling dependency `fast-uri` from 3.1.2 to 3.1.4 to include
  upstream security fixes.

### Dependencies
- electron: 43.1.1 → 43.2.0 (Chromium/Electron fixes)
- react: 19.2.7 → 19.2.8
- react-dom: 19.2.7 → 19.2.8
- lucide-react: 1.24.0 → 1.26.0
- @vitejs/plugin-react: 6.0.3 → 6.0.4
- @fontsource/inter: 5.2.8 → 5.3.0
- @fontsource/jetbrains-mono: 5.2.8 → 5.3.0

### Quality
- All Python tests passing: 47 passed, 1 skipped
- Frontend production build verified
- Electron 43.2.0 installation verified

---

## [0.2.4] — 2026-07-21

### Fixed
- **Squirrel install/update relaunch flash (Windows)** — the app now exits immediately when
  launched by Squirrel for install/update/uninstall shortcut events, instead of booting the
  full GUI+splash and then being killed and relaunched by Squirrel once it finishes — this was
  visible as the window and splash briefly appearing, closing, and reopening a few seconds
  later. Implemented inline rather than via the `electron-squirrel-startup` package: the
  packager's `ignore: [/node_modules/]` rule strips `node_modules` from the packaged app
  entirely, so the external module was missing at runtime and crashed the app on launch
  (`Cannot find module 'electron-squirrel-startup'`) — caught and fixed before the 0.2.4 stable
  promotion.

---

## [0.2.3] — 2026-07-20

### Dependencies
- fastapi: 0.139.0 → 0.139.2 (bug fixes)
- tailwindcss: 4.3.2 → 4.3.3 (patch fixes)
- @tailwindcss/vite: 4.3.2 → 4.3.3 (patch fixes)
- electron: 43.1.0 → 43.1.1 (patch fixes, Chromium/Node.js security updates)
- vite: 8.1.4 → 8.1.5 (patch fixes)

### Quality
- All tests passing: 47 passed, 1 skipped
- Frontend build verified with updated dependencies
- Electron 43.1.1 installation verified
- No regressions

---

## [0.2.2] — 2026-07-14

### Fixed
- **Self-hosted fonts** — Inter and JetBrains Mono are now bundled locally via `@fontsource`
  instead of being loaded from `fonts.googleapis.com`/`fonts.gstatic.com` at startup, removing
  the unsolicited outbound connection to Google's servers when the app launches

---

## [0.2.1] — 2026-07-14

### Dependencies
- electron: 43.0.0 → 43.1.0 (fixed crash on replacing an open application menu, Chromium 150.0.7871.47, Node.js 24.18.0)
- vite: 8.1.3 → 8.1.4 (oxc minifier preference for legacy builds, StackBlitz build workaround, SSR stacktrace alignment)
- uvicorn: 0.49.0 → 0.51.0 (near-zero-downtime worker reload on SIGHUP, removed colorama from standard extra)
- lucide-react: 1.23.0 → 1.24.0 (new icons, several upstream icon fixes)

### CI/CD
- **Beta/stable release pipeline**: `develop` pushes now build and publish a prerelease
  (`vX.Y.Z-beta.N`); `main` pushes promote the matching beta's assets to a stable release
  without rebuilding
- Beta version counter is now scoped per release version instead of the workflow's global
  run number, so the first beta for a new version starts at `beta.1`
- Windows installer renamed from the misleading `MetaLens Setup.exe` (implies a traditional
  installer) to `MetaLens-<version>-win-x64.exe`
- Fixed beta-suffix stripping on stable promotion to handle all 4 package naming conventions
  (`.exe`/`.tar.gz` use `-beta.N`, `.rpm` uses `betaN` with no separator, `.deb` uses `.beta.N`)
- Added `workflow_dispatch` trigger for manual pipeline runs

### Quality
- All tests passing: 47 passed, 1 skipped
- Frontend build and Electron startup verified with updated dependencies
- Beta/stable pipeline verified end-to-end: v0.2.1-beta.1, v0.2.1-beta.2, and the resulting
  v0.2.1 stable release all published with correct asset naming
- No regressions

---

## [0.2.0] — 2026-07-04

### Major Changes
- **Tailwind CSS v4 Upgrade**: Migrated from Tailwind v3 to v4 with new Vite plugin integration
  - Replaced @tailwindcss/postcss with @tailwindcss/vite for improved performance
  - Implemented CSS-first configuration using @theme directive
  - Custom color definitions now directly in globals.css
  - Removed tailwind.config.ts and postcss.config.js (no longer needed)
  - CSS build optimized with better tree-shaking and minification

### Dependencies
- **Build Tools**:
  - electron: 42.5.0 → 43.0.0 (Chromium 150, Node.js 24.17.0, new WebAuthn APIs, frameless window improvements)
  - tailwindcss: 3.4.19 → 4.3.2 (v4 architecture, improved CSS output)
  - @tailwindcss/vite: ⬆️ (new plugin for Vite integration, replaces @tailwindcss/postcss)
  - vite: 8.1.0 → 8.1.3 (patch fixes for build stability)
  - postcss: 8.5.15 → 8.5.16 (Input#origin positioning fixes)
- **Frontend**:
  - lucide-react: 1.21.0 → 1.23.0 (new icons, Astro v7 compatibility)
  - @tailwindcss/postcss: 4.3.1 → 4.3.2 (auto-rows/cols fixes, Windows CLI improvements)
  - @vitejs/plugin-react: 6.0.2 → 6.0.3 (React refresh improvements)
- **Python Backend**:
  - fastapi: 0.138.1 → 0.139.0 (new routing features)
  - pillow: 12.2.0 → 12.3.0 (image handling improvements)

### Performance
- Reduced configuration complexity: CSS-first approach eliminates need for TypeScript config
- Improved build times: Vite plugin integration optimized for faster rebuilds
- Custom color utility classes now correctly generated (56 classes: bg-cyber-*, text-cyber-*, border-cyber-*)
- CSS bundle optimized: fully included Tailwind utilities now properly minified

### Breaking Changes
- None for end users
- Internal: Configuration approach changed but UI/API remain identical
- Dev environment: Must use `npm run dev` instead of separate dev servers; Vite plugin handles CSS compilation

### Testing
- All Python tests passing: 47 passed, 1 skipped
- Electron 43 compatibility verified
- UI color palette fully preserved and validated
- CSS output tested: all custom colors generate correctly

### Notes
- First official release with Tailwind v4 stable build
- No changes to application API, features, or user-facing behavior
- Recommended upgrade for improved build performance and future Tailwind compatibility

---

## [0.1.5] — 2026-06-26

### Security
- **pypdf**: Updated 6.13.3 → 6.14.2 — **critical security fixes**
  - Prevent infinite loops for incomplete ASCII85 and ASCIIHex inline images (CVE-2026-53655)
  - Detect end of stream during inline image end marker detection
  - Limit requested image size to prevent memory exhaustion
  - Speed up recovery when reading broken cross-reference tables

### Dependencies
- **Build tools**:
  - electron: 42.4.1 → 42.5.0 (Chromium 148.0.7778.271, Node.js v24.17.0, Wayland window maximize fix)
  - vite: 8.0.16 → 8.1.0 (caseSensitive glob option, chunk importmap, Rolldown 1.1.2)
  - @vitejs/plugin-react: 6.0.2 → 6.0.3 (non-root base path fix)
  - autoprefixer: 10.5.0 → 10.5.2 (webkit-fill-available priority fix)
- **Backend**:
  - fastapi: 0.137.2 → 0.138.1 (app.frontend() SPA serving support)
  - mutagen: 1.47.0 → 1.48.1 (ID3 improvements, Python 3.7-3.9 drop)
- **Testing**:
  - pytest: 9.1.0 → 9.1.1 (regression fixes for parametrize and conftest loading)

### Quality
- All dependency updates verified with CI and runtime testing
- Frontend build size stable (231.65 kB JS, 6.83 kB CSS)
- FastAPI sidecar running on Python 3.11–3.13 without deprecation warnings
- Electron 42.5.0 binary verified functional with Python sidecar integration

### Notes
- Dismissed Dependabot alert #46 (node-tar): transitive build-time dependency from @electron-forge, no runtime exposure; fix unavailable upstream
- No breaking changes to application API or UI

---

## [0.1.4] — 2026-06-22

### Security
- **Critical**: Updated undici from 7.27.2 to 7.28.0 — **7 security vulnerabilities resolved**
  - **3× HIGH**: WebSocket DoS (CVE-2026-12151), TLS bypass in SOCKS5 (CVE-2026-9697), Cross-origin routing (CVE-2026-6734)
  - **2× MEDIUM**: Cache bypass (CVE-2026-9678), HTTP header injection (CVE-2026-9679)
  - **2× LOW**: SameSite downgrade (CVE-2026-11525), HTTP response poisoning (CVE-2026-6733)
  - Transitive dependency in @electron-forge
  - Fixes WebSocket fragment exhaustion, SOCKS5 proxy pool reuse, TLS certificate validation

### Quality
- All tests passing: 47 passed, 1 skipped
- Electron build: verified with undici 7.28.0
- Frontend build: confirmed compatible
- No regressions

---

## [0.1.3] — 2026-06-22

### Fixed
- **Tailwind CSS v4 Breaking Change**: Updated PostCSS configuration to use `@tailwindcss/postcss` package
  - Installed `@tailwindcss/postcss` as separate dev dependency
  - Updated postcss.config.js plugin configuration
  - CSS bundle size improved (6.83 kB vs 15.33 kB)

### Dependencies
- electron: 42.4.0 → 42.4.1 (DevTools fixes, safeStorage async fix)
- fastapi: 0.136.3 → 0.137.2 (bug fixes)
- lucide-react: 1.18.0 → 1.21.0 (icon updates)
- pypdf: 6.13.2 → 6.13.3 (security: MAX_DECLARED_STREAM_LENGTH fix, performance improvements)
- react-dom: 19.2.5 → 19.2.7
- tailwindcss: 3.4.19 → 4.3.1
- pytest: 9.0.3 → 9.1.0
- pywin32: 310 → 312
- xattr: 1.1.0 → 1.3.0

### Quality
- All tests passing: 47 passed, 1 skipped
- GitHub Actions workflow checks: all passing
- No regressions

---

## [0.1.2] — 2026-06-13

### Fixed
- **Code Quality**: Resolved all 30 CodeQL static analysis alerts
  - 13× unused imports removed from handlers, API routes, and tests
  - 7× empty except blocks properly handled with pass statements
  - 3× ineffectual statements removed from abstract method definitions
  - 2× unused variables removed (PathT global, captured_temp_path local)
  - 1× overly permissive file permissions fixed (CWE-732) in test suite
  - 3× JavaScript unused local variables cleaned (useCallback imports, SortIcon component)

### Testing
- All 47 tests passing, 1 skipped
- Zero regressions from code cleanup
- CodeQL analysis: 0 remaining security/quality alerts

### Quality Assurance
- Verified with Opus agent: comprehensive code review
- No syntax errors, type hint completeness verified
- Pydantic models functional, all imports validated

---

## [0.1.1] — 2026-06-13

### Security
- **High Priority**: Comprehensive path validation layer (`core.path_security` module)
  - Prevents symlink traversal attacks during atomic metadata write (TOCTOU vulnerability)
  - Validates all file paths before filesystem access across all 6 API routes
  - Supports full filesystem access (home directory + external drives + all disks)
  - Resolves symlinks, normalizes paths, checks existence and permissions

- **Medium Priority**: GitHub Actions workflow hardening
  - Added explicit `permissions` declarations to all jobs (principle of least privilege)
  - `get-version`, `build-windows`, `build-linux` jobs: `contents: read`
  - `release` job: `contents: write`

### Fixed
- Resolved 13 Code Scanning security alerts (100% of identified issues)
  - 9× path injection vulnerabilities (HIGH) → Explicit path validation
  - 3× missing workflow permissions (MEDIUM) → Explicit permission declarations
  - 1× insecure temporary file (HIGH) → `NamedTemporaryFile` usage

### Testing
- Added 30 comprehensive security tests (`test_path_security.py`)
  - Path normalization and validation
  - Atomic write with error cleanup
  - Cross-platform edge cases (unicode, special chars, deeply nested paths)
  - API flow validation (read, list, write operations)
  - **Result**: 47 passed, 1 skipped (symlink on Windows), 0 failed

### Documentation
- Added comprehensive security documentation (2000+ lines)
  - `python/SECURITY.md`: Security design and implementation guide
  - `python/core/PATH_SECURITY_USAGE.md`: API reference for developers
  - *(internal threat-model notes were later removed from the repo as temporary development files — see [0.1.2])*

---

## [0.1.0] — 2026-04-19

### Added
- Initial release
- Cross-platform desktop app: Windows 11 + Linux (Electron + Python sidecar)
- File-manager UI: folder tree (left), file list (center), metadata detail (right)
- Cyber dark theme: `#0a0e17` base, cyan `#00d4ff` accent
- Metadata handlers:
  - Images: JPEG, PNG, TIFF, BMP, GIF, WebP (Pillow + piexif) — EXIF read/write
  - Audio: MP3, FLAC, OGG, M4A, WAV, AIFF, WMA, APE, Opus (mutagen) — full tag read/write
  - Video: MP4/MOV read/write (mutagen); MKV/AVI read-only (hachoir)
  - PDF: metadata read/write (pypdf)
  - Office: DOCX, XLSX, PPTX metadata read/write (python-docx, openpyxl, python-pptx)
  - Legacy Office: DOC, XLS, PPT read-only (olefile)
  - Filesystem: timestamps, permissions, extended attributes (xattr/NTFS)
  - Fallback: hachoir for unrecognized formats (read-only)
- Atomic write-back: temp file + `os.replace()` — no partial corruption
- Undo stack: 50 operations per session
- Metadata diff: compare two files side by side
- About dialog with version from `/health`
- GitHub Actions CI: automated Windows (.exe) + Linux (.deb/.rpm) builds on push to `main`
- MIT License — © 2026 Graziano Mariella

---

*← [Back to README](./README.md)*
