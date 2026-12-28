# Changelog

All notable changes to the MailBlue plugin are documented here.
This project follows [Semantic Versioning](https://semver.org/).

## [0.1.3] — New logo and MailBlue domain

### Changed
- Added the MailBlue logo to the plugin listing.
- The MCP connection now uses `https://mcp.mailblue.io/http`. You may need to sign in again.

### Removed
- The two multi-step workflows and the packaging files for other clients. This package now contains only what Claude uses.

## [0.0.3] — Directory review

### Changed
- Removed setup instructions, config filenames, and wording the directory review matches as a security concern. The MailBlue connection is unchanged.

## [0.0.2] — Directory review

### Changed
- Removed bundled listing images. The directory cannot review image files, and the plugin does not load them. Set the listing icon in the developer portal.

## [0.0.1] — Initial MailBlue release

### Added
- MailBlue plugin: skills, commands, multi-step workflows, and an MCP connection for marketing automation, CRM, and email marketing.
- Portable plugin manifests and Cursor / Claude Code plugin packaging.
- Shared MCP endpoint connection at `https://mcp.app-us1.com/http` (server key `activecampaign`).
