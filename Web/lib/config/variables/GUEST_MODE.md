# Variable: GUEST\_MODE

> `const` **GUEST\_MODE**: `boolean`

Defined in: [lib/config.ts:9](https://github.com/Vorpalin/emulators-collection/blob/8bac0d52421c4a4ff0b51a87c7694071762532a2/web/src/lib/config.ts#L9)

Guest mode: the site is served without a login screen and without Supabase.

Enabled at build time with `VITE_GUEST_MODE=true`. ROMs, game metadata and
battery saves already live in this browser's IndexedDB, so the only things
that change are authentication (replaced by a fixed guest user) and the user
settings (kept in localStorage instead of Supabase).
