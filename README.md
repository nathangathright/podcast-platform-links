# Podcast Platform Links

Podcasting is distributed, so linking to a show or episode is different on every platform. This guide documents the link formats you can observe for each one: which links you can build from open podcast identifiers (Apple Podcasts ID, feed URL, podcast GUID, Podcast Index IDs), which need the platform's own ID or an API lookup, and which URL schemes open each app.

**Browse it at [nathangathright.github.io/podcast-platform-links](https://nathangathright.github.io/podcast-platform-links/).** You can search, filter by tag or link type, and link to a single platform.

The data is also published as JSON at [`platforms.json`](https://nathangathright.github.io/podcast-platform-links/platforms.json).

## Add or fix a platform

Every platform is one record in [`_data/platforms.json`](_data/platforms.json), and the site is built from that file.

1. Edit or add the platform's record. Keep records sorted by `id`. [`schema.md`](schema.md) describes each field, the placeholders and the tags.
2. Run the validator. It needs only Node.

   ```sh
   node scripts/validate.mjs
   ```

3. Open a pull request with an example URL for each link you add or change, and what it opened. **Validate data** checks the submitted JSON on every pull request, including forks. It uses the validator from `main`. If you need a new schema rule, get that change merged before submitting data that depends on it.

In the pull request, please also answer these where they apply. "Didn't check" is a fine answer.

- **Timestamps:** can an episode link start at a given time? Include an example, and record the format in [`timestamp`](schema.md#timestamps).
- **Older episodes:** does a link to an old episode work? Try one from outside the show's 100 most recent, if it has that many.
- **New shows:** what happens with a show the platform hasn't seen before? Try a new or obscure show's Apple Podcasts ID or feed URL, then try the same link again a few minutes later. Tell us what you saw each time.
- **Other limits:** does anything else affect whether a link works, such as region, account, app version or which shows are included?

Put anything that people building links need to know in the record's `notes`.

You can edit the file in GitHub's web editor without cloning the repo.
