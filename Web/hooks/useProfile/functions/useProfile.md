# Function: useProfile()

> **useProfile**(): `object`

Defined in: [hooks/useProfile.ts:11](https://github.com/Vorpalin/emulators-collection/blob/3fbf22b9da06d947051a296ca9d9469b5276ee3e/web/src/hooks/useProfile.ts#L11)

A custom React hook for managing the user's profile information.
It fetches the username of the currently authenticated user from the Supabase database.
The hook updates the username state whenever the user changes.

## Returns

`object`

An object containing the username of the authenticated user, or null if no user is authenticated.

### username

> **username**: `string` \| `null`
