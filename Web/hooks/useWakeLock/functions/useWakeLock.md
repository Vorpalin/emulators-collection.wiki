# Function: useWakeLock()

> **useWakeLock**(`active`): `void`

Defined in: [hooks/useWakeLock.ts:12](https://github.com/Vorpalin/emulators-collection/blob/c49ba10dbcb5c7620f94f6b92658e95e85cfec74/web/src/hooks/useWakeLock.ts#L12)

Keeps the screen awake while `active` is true (e.g. during gameplay on a phone, where the
display would otherwise dim after a few seconds without touch input).

The browser releases a wake lock whenever the tab is hidden, so it is requested again when
the page becomes visible. Browsers without the Screen Wake Lock API, or that deny the
request (battery saver, for instance), are silently left alone: the screen just dims as usual.

## Parameters

### active

`boolean`

Whether the screen should be kept awake.

## Returns

`void`
