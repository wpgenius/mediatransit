# Requirements

What this plugin must do, for the people and the coding agents who change it.
Keep it short and true; update it in the same pull request as a change it describes.

## Purpose

Move a media library from one WordPress site to another with a CSV file, or
transfer media between subsites of a multisite network, keeping each file's
year/month path in the uploads folder.

## Users

- Administrators moving a site's media to another site.
- Super admins copying media between subsites of a network.

## Must-have features

- **Export** (*Media → Export / Import*): a CSV of every media item with its URL,
  path, title, caption, description, alt text, upload date and file type.
- **Import** of that CSV in AJAX batches with a progress bar and *Resume*. Each item
  is skipped if the library already has it, registered if the file is already in
  uploads, or (optional) downloaded from its original URL.
- Only file types the site allows; downloads are checked against their real type.
- If a different file already uses the path, the new one gets a numeric suffix.
- **ID mapping:** a CSV of old and new attachment IDs and URLs after the import.
- **Network transfer** (*Network Admin → Sites → Media Transfer*): copies media
  between two subsites on the server, without a CSV or HTTP downloads.
- **Permissions:** export needs `manage_options`; import also needs `upload_files`;
  the network transfer needs `manage_network_options`.
- **Filters:** `mlei_batch_size` (5) and `mlei_download_timeout` (60 seconds).

## Out of scope

- Changing posts, pages or other content, and searching and replacing URLs.

## Supported versions

- WordPress 6.2 or later (`Requires at least`), tested up to the latest release.
- PHP 7.4 to 8.5 (`Requires PHP`).
- Single site and multisite.

## Dependencies and outside services

- No runtime dependencies beyond WordPress; Composer and npm packages are for
  development only and don't ship.
- No third-party services or tracking. The only outside requests are the file
  downloads from the URLs in the imported CSV, when that option is ticked.

## Data stored

- Import jobs: the options `mlei_jobs` and `mlei_job_<id>` (network options on
  multisite). Jobs older than a day are removed when the next import starts.
- Post meta `_mlei_source_url` on imported items: the URL the file came from.
- Uninstall removes all of these, on every site of a network. Imported media stays.
