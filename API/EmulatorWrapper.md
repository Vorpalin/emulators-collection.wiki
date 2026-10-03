# `EmulatorWrapper`

**Type:** class

JavaScript-facing wrapper around a Console. Pointers returned by framebufferPtr()/audioPtr() point into WASM memory: read them with Module.HEAPU8 / Module.HEAPF32 right after stepFrame().

## Functions

### `load(const std::string &type, const val &rom)`

**Return type:** `bool`

**Source:** `src/wasm/bindings.cc`

### `setSampleRate(int hz)`

**Return type:** `void`

**Source:** `src/wasm/bindings.cc`

### `reset()`

**Return type:** `void`

**Source:** `src/wasm/bindings.cc`

### `stepFrame()`

**Return type:** `void`

**Source:** `src/wasm/bindings.cc`

### `setKey(int key, bool pressed)`

**Return type:** `void`

**Source:** `src/wasm/bindings.cc`

### `isHalted() const`

**Return type:** `bool`

**Source:** `src/wasm/bindings.cc`

### `width() const`

**Return type:** `int`

**Source:** `src/wasm/bindings.cc`

### `height() const`

**Return type:** `int`

**Source:** `src/wasm/bindings.cc`

### `framebufferPtr() const`

**Return type:** `uintptr_t`

**Source:** `src/wasm/bindings.cc`

### `audioFrameCount() const`

**Return type:** `int`

**Source:** `src/wasm/bindings.cc`

### `audioPtr() const`

**Return type:** `uintptr_t`

**Source:** `src/wasm/bindings.cc`

## Variables

### `std::unique_ptr< Console > console_`

### `int sampleRate_`

---

*Automatically generated from Doxygen XML.*
