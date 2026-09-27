Use the website’s editing tools where they exist. They keep permissions, review, and change records together.

## Events and announcements

A content editor prepares a draft in **Content Studio** at `/staff/content` and submits it for review. A different authorised publisher reviews it before publication. If changes are requested, update the draft and resubmit it.

Creating, approving, and publishing are separate actions. A saved draft is not public. Check the published page after a change.

## Resources

Verified members can suggest resources from `/resources`. Suggestions go through review before appearing publicly. Use a clear title, an original source link, and the closest available category. The allowed categories are defined in `spa/shared/resourceHub.js` and `spa/shared/resourceCategories.js`.

## Organisation opportunities

Organisation owners and representatives can post through `/ngo`. Viewer seats cannot edit. An organisation’s first posting is held for review. Later postings can publish immediately once the organisation is trusted; staff can change that status or unpublish a posting.

## Content stored with the code

Live content is stored through Payload collections. `data/fixtures.json`, the resource catalogue, and `data/wg-sections/` provide public seed and reference material; changing a file does not automatically update the database.

For a file change:

1. Find the existing item and keep its stable ID.
2. Use a reliable public source and check dates and time zones.
3. Change only the relevant public fields.
4. Run `node scripts/content/check-content.js`, then the normal contribution checks.
5. Open a pull request with the source link and a short explanation.

The content check validates `data/fixtures.json` and the working-group list. It does not prove that every external link or deadline is current. Never add private group links, member records, or credentials to a public file.

Assistant tools use the same live API. See [Agent tools](https://github.com/youngo-consitutency/hub/wiki/Agent-tools) before using them, especially for updates that can publish immediately.

Code references: [content workflow](https://github.com/youngo-consitutency/hub/blob/main/src/lib/content.ts), [public content store](https://github.com/youngo-consitutency/hub/blob/main/src/lib/views.ts), [content validation](https://github.com/youngo-consitutency/hub/blob/main/scripts/content/check-content.js).
