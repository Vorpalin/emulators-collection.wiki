# Function: useProfile()

> **useProfile**(): `object`

Defined in: [hooks/useProfile.ts:12](https://github.com/Vorpalin/emulators-collection/blob/31923838f7c56e5b0c4f44ea87a9776f75673e0e/web/src/hooks/useProfile.ts#L12)

A custom React hook for managing the user's profile information.
It fetches the username of the currently authenticated user from the Supabase database.
The hook updates the username state whenever the user changes. In guest mode there is no
profile, so no request is made.

## Returns

`object`

An object containing the username of the authenticated user, or null if no user is authenticated.

### username

> **username**: `string` \| `null`
