# Changelog

Published release entries are based on verified GitHub tags and publication dates. Pending changes are identified separately.

## 1.8.1 - 2026-11-25

- Fixed the playback-history database migration to use Moodle's valid `XMLDB_TYPE_INTEGER` field type.
- Added regression tests for schema creation and migration retries, distinguishing the auto-increment primary key from ordinary integer fields.

**Comparison:** [1.8.0...1.8.1](https://github.com/EduardoKrausME/moodle-media_supervideo/compare/1.8.0...1.8.1)

## 1.8.0 - 2026-11-24

- Added support for YouTube, Vimeo (including unlisted videos), HLS/M3U8, MP4, WebM, OGG and common audio formats.
- Added personal playback history and resume for authenticated users in supported contexts, with independent media identities and signed context validation. No academic grade or completion is changed.
- Added database installation and upgrade, privacy export and deletion, and history cleanup observers.
- Corrected fallback URL escaping and added PHP and JavaScript regression tests.
- Increased the minimum Moodle version from 4.1 to 4.2 and updated the SuperVideo dependency.
- Build: 2026112401.

**Comparison:** [1.7.12...1.8.0](https://github.com/EduardoKrausME/moodle-media_supervideo/compare/1.7.12...1.8.0)

## 1.7.12 - 2026-11-24

- Added a security reporting policy, removed remaining installation directions from the README, and serialized the release workflow.
- Updated release metadata.

**Comparison:** [1.7.11...1.7.12](https://github.com/EduardoKrausME/moodle-media_supervideo/compare/1.7.11...1.7.12)

## 1.7.11 - 2026-10-15

- Updated the plugin icon.
- Updated CI database services to PostgreSQL 17 and MariaDB 11.4 and adjusted MariaDB health checks.

**Comparison:** [1.7.10...1.7.11](https://github.com/EduardoKrausME/moodle-media_supervideo/compare/1.7.10...1.7.11)
