# Function: useProfile()

> **useProfile**(): `object`

Defined in: [hooks/useProfile.ts:13](https://github.com/Vorpalin/emulators-collection/blob/d263edc677e061c1a653e7ea6a28fc683172f490/web/src/hooks/useProfile.ts#L13)

A custom React hook for managing the user's profile information.
It fetches the username of the currently authenticated user from the Supabase database.
The hook updates the username state whenever the user changes. In guest mode there is no
profile, so no request is made.

## Returns

`object`

An object containing the username of the authenticated user, or null if no user is authenticated.

### username

> **username**: `string` \| `null`
