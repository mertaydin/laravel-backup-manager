## [0.8.25] - 2026-12-22

### Security and maintenance
- Add scheduled Composer vulnerability audits and a dedicated security workflow.
- Add weekly Dependabot updates for Composer dependencies and GitHub Actions.
- Pin CI actions to current immutable releases, including setup-php 2.41.0 and checkout v7.

## [0.8.24] - 2026-12-10

### Dependencies
- Extend PHPUnit compatibility through version 13.
- Require Laravel Pint 1.30 or newer while retaining PHP 8.2 compatibility.
- Resolve current compatible development dependencies in CI.

# Changelog

## [0.8.15] - 2026-11-25

### Fixed
- Delete backup artifacts by explicit object keys across every configured storage target, including Cloudflare R2 and other S3-compatible disks.
- Verify that each configured target is empty after deletion and report targets where deletion fails.
- Allow orphaned secondary copies to be deleted when the primary backup copy is already missing.
- Check protection metadata across all replicas before deleting any copy.

### Tests
- Add regression coverage for local and R2 deletion, missing primary copies, and protected replicas.

## [0.8.15] - 2026-11-25

### Fixed
- Fix backup deletion across all configured storage targets, including Cloudflare R2, by deleting explicit object keys instead of relying on directory deletion.
- Verify that each target is empty after deletion and report targets that could not be cleared.
- Allow deletion of orphaned secondary copies when the primary copy is missing.
- Respect deletion-protection metadata found on any replica before deleting any copy.
- Add regression coverage for local and R2 deletion, missing primary copies, and protected replicas.

## [0.8.14] - 2026-11-24

### Added
- Persist backup execution and storage health-check history in the new `backup_manager_activity` table, including status, timestamps, failure messages, and duration.
- Add a dashboard retention preview that lists expiry candidates without deleting anything and reports protected/invalid items separately.
- Add configurable minimum temporary-filesystem free space checks before backup creation.
- Add local filesystem usage threshold warnings in Storage Management; remote storage capacity is never guessed.
- Prevent rapid duplicate dashboard backup requests with a configurable per-profile deduplication window.
- Add a live countdown to the next scheduled backup and the `/` keyboard shortcut to focus backup search.

### Documentation
- Document the new migration, storage warning limits, free-space threshold, and deduplication settings.


## [0.8.13] - 2026-11-24

Release: v0.8.13

### Added
- Add dashboard actions to repeat an existing backup and edit its label, note, and tags across configured copies.
- Add bulk protect, unlock, and delete actions; protected backups are skipped during bulk deletion.
- Show individual database and application artifact sizes in backup history.
- Add a combined ZIP download containing the manifest, checksums, and all listed artifacts.
- Add safe cross-disk backup copying without overwriting an existing destination backup.
- Add a dashboard retry action for the last failed backup, preserving its original options and recording execution timing in the last-run status.
- Add filtered CSV export to the Reports page, including separate database and application artifact sizes.
- Protect CSV text fields against spreadsheet formula injection and add feature coverage for the download response.

### Notes
- This release adds dashboard quick operations, complete ZIP downloads, cross-disk copies, failed-backup retry, and CSV reports.
- A persistent, multi-entry historical audit log for every backup and storage test is not included in this release.


## [0.8.12] - 2026-11-24

Release: v0.8.12

### Added
- Added a dedicated Reports page to the dashboard navigation, with backup inventory, per-disk storage usage, valid/invalid manifest counts, backup types, protected backup counts, and latest backup summary.
- Added date, status, and storage-target filters plus JSON report export.

### Notes
- The report reflects current backup manifests on configured storage targets. Full historical restore/verification event auditing is not represented as a persisted event log in this release.


## [0.8.11] - 2026-11-24

Release: v0.8.11

### Improved
- Refined Google Drive connection settings with a clear connection state, grouped credentials, and a dedicated callback URI panel.
- Reworked automatic backup scheduling into a responsive settings layout with a prominent enable state and cron guidance.
- Presented Laravel Filesystem disks as compact provider rows with clearer names and per-disk permission test actions.
- Standardized dashboard asset cache versioning at 0.8.12.


## [0.8.10] - 2026-11-24

### Improved
- Redesigned backup destination selection as a compact, responsive provider list with clearer selected states and live selection feedback.
- Refined the destination summary, helper note, and save action for improved hierarchy and mobile usability.
- Bumped dashboard asset cache version to 0.8.11.

## [0.8.8] - 2026-11-23

### Added
- Native Google Drive Filesystem adapter with OAuth, resumable uploads, paginated inventory, download, deletion, and folder support.
- Storage dashboard controls to choose one or multiple backup destinations, including Google Drive-only backups without a local mirror.
- Configurable Google Drive root folder ID and read/write/list/delete permission checks.

### Improved
- Backup integrity verification, restore, pruning, protection, and dashboard history work against the selected Google Drive destination.
- Long-running Google Drive uploads and downloads are not cut off by the default HTTP timeout.
- Dashboard asset cache version defaults to 0.8.8.


### Added
- Google Drive is available as a real Laravel Filesystem destination for backup upload, inventory, checksum verification, download, restore, and deletion.
- The storage dashboard can select one or multiple backup destinations, including Google Drive-only mode without a local mirror, and configure the target Drive folder ID.
- Google Drive destination checks verify listing, write, read, and delete permissions.

## [0.8.7] - 2026-11-23

### Added
- Dashboard and backup-details controls for permanent or time-limited deletion protection, with reason, status, and unlock actions in all six locales.
- Per-profile cache locks that reject overlapping backup runs; configurable lock lifetime through BACKUP_MANAGER_LOCK_SECONDS.

### Improved
- Dashboard history, downloads, details, and integrity verification now include all configured backup destination disks.
- Downloads fall back to another configured copy when the selected disk is missing the requested artifact.
- Dashboard asset cache version defaults to 0.8.7.

### Existing backup engine features
- Manifest-based deletion protection honored by manual deletion and retention pruning.
- Configurable retry attempts for manual and scheduled backup commands.
- Multiple additional Laravel Filesystem destinations with preflight checks.
- Optional email and Slack notifications for successful and failed backups.
- Verified backup manifest comparison through `backup:compare`.
- Backup inventory and storage usage reports through `backup:report`.
- GZIP and ZIP structure validation during backup verification.
- S3 multipart upload for large artifacts when supported by the AWS SDK adapter.
- PostgreSQL and SQLite database dump/restore support alongside MySQL.
- Dashboard queue retries and the `backup:protect` command for permanent or time-limited deletion protection.

## [0.7.0] - 2026-11-23

### Added
- Storage health checks for connection, listing, write, read, and delete permissions.
- Backup preflight validation for storage access, MySQL tooling, required PHP extensions, and temporary workspace permissions.
- Backup labels, notes, tags, and configurable naming templates.
- Backup history filtering by search text, date range, storage disk, backup type, and manifest status.
- A backup details page showing artifact sizes and SHA-256 checksums.
- Automatic post-upload SHA-256 and file-size verification, configurable through `BACKUP_MANAGER_VERIFY_AFTER_UPLOAD`.
- Lifecycle events: `BackupCompleted`, `BackupFailed`, `BackupDeleted`, and `BackupRestored`.
- Dashboard display of the next scheduled backup and total stored artifact size.
- Interactive confirmation before destructive restore operations.

### Improved
- Backup history includes the configured remote disk and local mirror without duplicate backup entries.
- Backup labels are generated from a configurable template when no custom label is supplied.
- Dashboard asset cache version defaults to `0.7.0`.

### Configuration
- `BACKUP_MANAGER_NAME_TEMPLATE` supports `:app`, `:date`, `:time`, and `:id` placeholders.
- `BACKUP_MANAGER_VERIFY_AFTER_UPLOAD` enables or disables post-upload verification.

## [0.6.3] - 2026-11-23

### Documentation
- Document the required `php artisan migrate` step and the `backup_manager_storage_settings` table used by Storage Management.

Release: v0.6.3

### Added
- Dashboard controls for enabling or pausing daily automatic backups, configuring the execution time and timezone, and setting age-based backup retention.
- Package scheduler command with overlap protection and retention cleanup after a successful scheduled backup.
- Encrypted persistent storage settings and initial native Google OAuth 2.0 / Drive API connection management without an external Google Drive Composer package. Google Drive is not yet a selectable backup destination in this release.

### Notes
- The host application must run Laravel's scheduler every minute for dashboard-configured automatic backups.


## [0.6.2] - 2026-11-23

Release: v0.6.2

- Fix Recent Backups list markup so all records share one list container and separators render correctly.
- Rebuild backup rows as a consistent responsive grid with metadata, size, and actions on dedicated rows.
- Improve narrow-screen wrapping for long artifact names and action buttons.


All notable changes to this project are documented in this file.

## [0.6.1] - 2026-11-23

### Fixed
- Rework backup list action controls into a responsive, wrapping grid row so artifact downloads, verification, and deletion remain consistently styled and usable.
- Add explicit light- and dark-theme styles for verify and delete actions.

### Improved
- Append a configurable version query parameter to dashboard CSS and JavaScript URLs to invalidate stale browser caches.
- Add feature coverage for versioned dashboard asset URLs.

## [0.6.0] - 2026-11-23

### Added
- Turkish README documentation with the same installation, configuration, usage, storage, queue, encryption, restore, and security guidance as the English README.
- Request-based dashboard authorization callback through the `BackupManager` facade.
- Laravel Pint configuration using the Laravel preset.
- Barryvdh Laravel IDE Helper as a development dependency, with Composer generation scripts.
- Composer dependency audit in CI.
- Regression tests for dashboard authorization and MySQL database identifier validation.

### Security
- Reject MySQL database identifiers that could be interpreted as command-line options by `mysqldump` or `mysql`.

## [0.5.0] - 2026-11-23

### Added
- Dashboard downloads for backup artifacts and manifests.
- Backup deletion across the configured storage disk and local mirror.
- Automatic local mirroring when backups are uploaded to remote disks.
- Background dashboard backup jobs with status polling.
- Optional Laravel queue connection and queue name configuration.

### Improved
- Retention pruning removes local and remote copies together.
- Backup operation messages are translated in all six dashboard languages.

## [0.3.0] - 2026-11-23

### Added
- Six dashboard languages: English, Turkish, Spanish, Simplified Chinese, Hindi, and Arabic.
- Persistent language selection using the Laravel session.
- Right-to-left dashboard layout for Arabic.
- Light, dark, and system theme preferences persisted in the browser.
- Standard Packagist, downloads, PHP, Laravel, CI, and license badges.

### Improved
- Dashboard interface now uses translation resources instead of hard-coded mixed-language labels.
- Backup action and verification feedback is translated.
- Package documentation and summary are fully in English.
- Laravel 13 compatibility is declared alongside Laravel 11 and 12.

