# Variable: GUEST\_MODE

> `const` **GUEST\_MODE**: `boolean`

Defined in: [lib/config.ts:9](https://github.com/Vorpalin/emulators-collection/blob/03cbf9288f024c25240671373bffea1565b9228f/web/src/lib/config.ts#L9)

Guest mode: the site is served without a login screen and without an account backend.

Enabled at build time with `VITE_GUEST_MODE=true`. ROMs, game metadata and
battery saves already live in this browser's IndexedDB, so the only things
that change are authentication (replaced by a fixed guest user) and the user
settings (kept in localStorage).
