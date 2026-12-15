# Function: useProfile()

> **useProfile**(): `object`

Defined in: [hooks/useProfile.ts:13](https://github.com/Vorpalin/emulators-collection/blob/61b7f1aff7cc0b903e9d587693d8b5692bfe52ab/web/src/hooks/useProfile.ts#L13)

A custom React hook for managing the user's profile information.
It fetches the username of the currently authenticated user from the Supabase database.
The hook updates the username state whenever the user changes. In guest mode there is no
profile, so no request is made.

## Returns

`object`

An object containing the username of the authenticated user, or null if no user is authenticated.

### username

> **username**: `string` \| `null`
