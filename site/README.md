# Patch Tester playground

[Launch Patch Tester](https://patchtester.leading.name/) to open the administrator component on Joomla 6 with PHP 8.4. Each browser runs its own copy.

## Try it

1. Choose **Fetch Data**. Wait for the completion message and close the dialog. The initial list is empty until GitHub responds.
2. Filter by the Joomla target branch. Pick a small change you have reviewed and follow the pull request's instructions to reproduce the issue.
3. Choose **Apply Patch**, repeat the test, then choose **Revert Patch** and verify that the original behaviour returns. Revert active patches before fetching again.

**Site** opens the exercise and a link back to Patch Tester. The pull requests come from [Joomla CMS](https://github.com/joomla/joomla-cms/pulls). Fetching and applying changes need network access and available GitHub API quota. This demo ships without credentials. Use a fresh local site and avoid changes that require rebuilding Joomla's assets.

**Reset site** beside **Admin** replaces this browser's local demo with a fresh copy. After an update, use a new session or reset if you want the new installation and can discard local changes.

## Updates

This fork keeps its configuration in `site/`. With GitHub Actions as the Pages source and `PLAYGROUND_FORK_PAGES=true`, **Refresh fork extensions** checks [the publisher's latest stable release](https://github.com/joomla-extensions/patchtester/releases/latest) daily at 03:23 UTC. It selects `com_patchtester_*.zip`, verifies the release checksum and tests a restored Joomla installation, Site navigation and Reset before promoting the update on `main`. A failed candidate leaves the previous release in place.

[The recipe](deploys/patchtester.json) records the installer URL and SHA-256. The matching ZIP in `site/packages/` is an unmodified copy from [the upstream project](https://github.com/joomla-extensions/patchtester) under its GPL licence. [The update configuration](updates.json) also enables upstream fork sync. The [fork guide](../docs/fork-playground.md) covers publication, rollback and workflow permissions.

The animated Joomla loader follows the [Leading.name starter](https://joomengine.leading.name/guide). This is an independent demonstration.
