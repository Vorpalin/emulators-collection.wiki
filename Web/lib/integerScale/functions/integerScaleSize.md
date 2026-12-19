# Function: integerScaleSize()

> **integerScaleSize**(`containerWidth`, `containerHeight`, `canvasWidth`, `canvasHeight`): [`IntegerScaleSize`](../interfaces/IntegerScaleSize.md) \| `null`

Defined in: [lib/integerScale.ts:10](https://github.com/Vorpalin/emulators-collection/blob/9be33c06d8a08fa7e5a62a2c0fea1fa3dc3ce919/web/src/lib/integerScale.ts#L10)

Calculate the largest whole-number canvas scale that fits in its container.
Returns null when source dimensions are invalid or the container is too small.

## Parameters

### containerWidth

`number`

### containerHeight

`number`

### canvasWidth

`number`

### canvasHeight

`number`

## Returns

[`IntegerScaleSize`](../interfaces/IntegerScaleSize.md) \| `null`
