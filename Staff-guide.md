Staff access should match the job someone needs to do. Being a content editor, a Membership Team member, or a working-group contact is different from being a platform administrator.

## Membership and accounts

The Membership Team works from `/team/membership`. Administrators use `/admin`. Review the account and the submitted information before changing membership status. Sensitive changes need a reason and are recorded where the workflow provides an audit trail.

Registration information can include personal and guardian details. Keep it inside the approved staff tools. Do not paste it into GitHub, the wiki, screenshots, or an assistant chat.

Account restrictions can end access or active sessions. Check the intended outcome before changing a lifecycle status. Follow the team’s membership policy; this guide does not grant authority to approve an application.

## Assign responsibilities

Give content contributors the editor or publisher responsibility they need. Use the working-group tools for group assignments. Reserve general administrator access for people who maintain the platform.

An administrator cannot remove their own admin role or expire or terminate their own account through the normal account tools. Another administrator must handle those changes.

## Set up the first administrator

For the root application, register and verify the account first. An authorised operator can then run:

```sh
export ADMIN_EMAILS='admin@example.org'
npm run bootstrap-admin
```

The operator must already have set `DATABASE_URL` for the intended database. This command promotes an existing verified account; it does not create one or choose a default address.

## Feedback and password support

Review feedback in the staff queue, record a useful status and note, and keep member details out of public bug reports. Password resets use the configured email delivery path. Do not publish reset links or ask members to send passwords.

Code references: [access rules](https://github.com/youngo-consitutency/hub/blob/main/server/lib/access.js), [admin routes](https://github.com/youngo-consitutency/hub/blob/main/server/routes/member/admin.js), [membership routes](https://github.com/youngo-consitutency/hub/blob/main/server/routes/member/teams.js), [admin setup](https://github.com/youngo-consitutency/hub/blob/main/scripts/admin/bootstrap-admin.js).

The [organisation and permissions guide](https://github.com/youngo-consitutency/hub/wiki/Organisation-and-permissions) sets out the proposed role boundaries and handover process.
