# Changelog

## 1.0.9
- Larger uploads: new option `upload_max_mb` (default 100 MB). PHP and nginx
  previously limited uploads to 2 MB / 1 MB. DokuWiki's `fetchsize` setting
  only applies to fetching external media and does not change this (#4).

## 1.0.8
- DokuWiki 2026-07-14d "Mort" (hotfix release with a security fix:
  the `at` parameter is always parsed to a timestamp).

## 1.0.7
- Prebuilt images from GitHub Container Registry: installs and updates no
  longer build locally.
