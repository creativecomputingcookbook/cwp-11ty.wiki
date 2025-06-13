Suppose that each implementation of the website defines its local tags through a "tags" collection in the Firestore, and that there is some way the recommended tags are served to each implementation.

If we have a page-writing interface, then it is best to show recommended tags on it (likely as a dropdown with data from a `fetch`), instead of merging them with local tags on build. Only the tags (recommended or locally defined) that are used are stored in the database, and removal of any recommended tag does not affect their local variant.

All approaches can be extended to multiple versions of recommendations; this can be done implementation-side through a configuration.

## Serving recommended tags

The approaches are really ordered in decreasing frequency of tag updates.

### Host an API

Host an API to expose recommended tags as a JSON.

**Pro:** this is the conventional way of doing it, and it allows using interfaces for managing recommended tags.

**Con:** cost, which is difficult to evaluate due to usage fluctuations.

**Notes:** additional interfaces could simply be merged with the indev infrastructure (read: the implementation we use to test things out), so the cost is likely already there. In that case the only additional cost is a serverless function (Google calls it "Cloud Run", AWS calls it "Lambda", etc.) for the API.

### Use the tags of a specific implementation as recommended

Allow each implementation to expose their tags as a JSON (which can be generated in the build process). The reference (or indev?) implementation should enable such.

**Pro:** no cost (beyond what is needed to host the reference implementation). Uses existing interface to manage tags.

**Con:** limits what tags can be used in the reference implementation if it is used in public (as the recommendations will affect all other implementations that source tags from it).

**Notes:** build time and caching could result in minor lag in delivering tag updates. Also it may incur traffic cost if the implementation is hosted in the cloud, but it can be done on, say, GitHub pages.

### Host a static JSON file to be pinged

Have a JSON file in a static host.

That "static host" would be GitHub (I do not think we should go out of our way to specifically use a static host or a pastebin, out of convenience). In that case there are CDNs, like JsDelivr (see [here](https://cdn.jsdelivr.net/gh/creativecomputingcookbook/cwp-11ty/)) or [Statically](https://statically.io/), that could speed up requests.

**Pro:** no cost.

**Con:** require manual editing of the file. Commit history could get messy if not well managed.

**Notes:** could use a CI to verify that the file is valid, but it does not prevent mistakes, only informing mistakes after they're made, which could interfere with builds. Could also use a simpler format like YAML, but it may not be effective in preventing mistakes either. It may be possible to have additional interfaces automatically edit that file, but that does not fix commit history.

### Include a static JSON file in the software

Have a JSON file in the repository. The page-writing interface should refer to the local file.

* **Pro:** no cost, and no network dependency.
* **Con:** all the cons of the previous approach, plus requiring pulls on the implementation side.
