# Variable: GUEST\_MODE

> `const` **GUEST\_MODE**: `boolean`

Defined in: [lib/config.ts:9](https://github.com/Vorpalin/emulators-collection/blob/ebb5c1e1c6ce8db8911f624614c5570e45252f34/web/src/lib/config.ts#L9)

Guest mode: the site is served without a login screen and without Supabase.

Enabled at build time with `VITE_GUEST_MODE=true`. ROMs, game metadata and
battery saves already live in this browser's IndexedDB, so the only things
that change are authentication (replaced by a fixed guest user) and the user
settings (kept in localStorage instead of Supabase).
