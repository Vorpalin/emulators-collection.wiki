# Function: integerScaleSize()

> **integerScaleSize**(`containerWidth`, `containerHeight`, `canvasWidth`, `canvasHeight`): [`IntegerScaleSize`](../interfaces/IntegerScaleSize.md) \| `null`

Defined in: [lib/integerScale.ts:10](https://github.com/Vorpalin/emulators-collection/blob/949ea1b6f8819fd15bd64b4d2f60a28a3ba36180/web/src/lib/integerScale.ts#L10)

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
