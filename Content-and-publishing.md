Use the website’s editing tools where they exist. They keep permissions, review, and change records together.

## Events and announcements

A content editor prepares a draft in **Content Studio** at `/staff/content` and submits it for review. A different authorised publisher reviews it before publication. If changes are requested, update the draft and resubmit it.

Creating, approving, and publishing are separate actions. A saved draft is not public. Check the published page after a change.

## Resources

Verified members can suggest resources from `/resources`. Suggestions go through review before appearing publicly. Use a clear title, an original source link, and the closest available category. The categories are staff-editable content in the `content-options` document — change them through the console, not in code.

## Organisation opportunities

Organisation owners and representatives can post through `/ngo`. Viewer seats cannot edit. An organisation’s first posting is held for review. Later postings can publish immediately once the organisation is trusted; staff can change that status or unpublish a posting.

## Content documents

The repository carries no content. Vocabulary, legal copy, catalogues and course material live as `content-documents` records, fetched through `GET /api/documents/:slug` and edited through the console. Adding or renaming a document is a code change (the consumer decides the slug); editing content is not.

| Document | Used for |
| --- | --- |
| `site` | Public website copy (home, COY, contact, resources pages) |
| `membership-policy` | Join gate — summary, policy meta and full policy text |
| `privacy-notice` | Registration and profile privacy text |
| `registration-options` | Registration vocabularies: regions, genders, nationalities, age bands, affiliations |
| `content-options` | Event types, resource kinds/categories, team and assignment labels, issue kinds |
| `membership-course` | Induction course modules, quiz questions and pass score |
| `directory` | Working-group directory topic labels |
| `policies` | Policy links and external document references |
| `library` | Library page copy and sections |
| `consultation` | Consultation questionnaire — contribution kinds and sections |
| `onboarding-faq` | Onboarding help content |
| `self-paced-map`, `wg-onboarding`, `wg-deck-brand` | Working-group onboarding materials |
| `connect` | Membership contact email shown in registration forms |

Server-side validation reads the same documents — the client never trusts its own lists. If a document is absent, endpoints degrade to non-empty checks rather than failing closed on content.

Assistant tools use the same live API and read these documents for vocabulary. See [Agent tools](https://github.com/youngo-consitutency/hub/wiki/Agent-tools) before using them, especially for updates that can publish immediately.

Code references: [content workflow](https://github.com/youngo-consitutency/hub/blob/main/src/lib/content.ts), [document endpoint](https://github.com/youngo-consitutency/hub/blob/main/src/endpoints/public.ts), [document hook](https://github.com/youngo-consitutency/hub/blob/main/spa/src/lib/documents.js).
