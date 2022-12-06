# Enumeration: TokensPersistence

Tokens persistence defines how and where will be tokens stored and when they will be cleared:
-   `LOCAL` (default) - Tokens are stored in `IndexedDB` data storage. The state will be persisted even when the browser window is closed. An explicit action (e.g. successful sign out) is required in order to clear that state.
-   `SESSION` - Tokens are stored in `SessionStorage`.
-   `NONE` - Tokens will only be stored in Redux Store and will be cleared when the window or activity is refreshed.

## Table of contents

### Enumeration Members

- [LOCAL](../wiki/TokensPersistence#local)
- [NONE](../wiki/TokensPersistence#none)
- [SESSION](../wiki/TokensPersistence#session)

## Enumeration Members

### LOCAL

• **LOCAL**

#### Defined in

[src/modules/tokens/modules/storage/constants/index.ts:9](https://github.com/AckeeCZ/petrus/blob/8ca92fc/src/modules/tokens/modules/storage/constants/index.ts#L9)

___

### NONE

• **NONE**

#### Defined in

[src/modules/tokens/modules/storage/constants/index.ts:8](https://github.com/AckeeCZ/petrus/blob/8ca92fc/src/modules/tokens/modules/storage/constants/index.ts#L8)

___

### SESSION

• **SESSION**

#### Defined in

[src/modules/tokens/modules/storage/constants/index.ts:10](https://github.com/AckeeCZ/petrus/blob/8ca92fc/src/modules/tokens/modules/storage/constants/index.ts#L10)
