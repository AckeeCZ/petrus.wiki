# Interface: PetrusCustomConfig<Config\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `Config` | extends [`PetrusConfig`](../wiki/PetrusConfig) = [`PetrusConfig`](../wiki/PetrusConfig) |

## Table of contents

### Properties

- [handlers](../wiki/PetrusCustomConfig#handlers)
- [initialState](../wiki/PetrusCustomConfig#initialstate)
- [logger](../wiki/PetrusCustomConfig#logger)
- [mapStorageDriverToTokensPersistence](../wiki/PetrusCustomConfig#mapstoragedrivertotokenspersistence)
- [oAuth](../wiki/PetrusCustomConfig#oauth)
- [selector](../wiki/PetrusCustomConfig#selector)
- [tokens](../wiki/PetrusCustomConfig#tokens)

## Properties

### handlers

• **handlers**: `Config`[``"handlers"``]

#### Defined in

[types/index.ts:307](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L307)

___

### initialState

• `Optional` **initialState**: `Partial`<[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)\>

Initial state of the `entities` reducer.

#### Defined in

[types/index.ts:305](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L305)

___

### logger

• `Optional` **logger**: `Config`[``"logger"``]

**`default`** Console

#### Defined in

[types/index.ts:287](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L287)

___

### mapStorageDriverToTokensPersistence

• `Optional` **mapStorageDriverToTokensPersistence**: `Partial`<`Record`<[`TokensPersistence`](../wiki/TokensPersistence), `StorageDriver`\>\>

Set a custom storage driver for a given `TokensPersistence`.

#### Defined in

[types/index.ts:312](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L312)

___

### oAuth

• `Optional` **oAuth**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `enforceAccessTokenScheme?` | `Config`[``"oAuth"``][``"enforceAccessTokenScheme"``] |
| `enforceRefreshTokenScheme?` | `Config`[``"oAuth"``][``"enforceRefreshTokenScheme"``] |
| `fetchAccessToken?` | `Config`[``"oAuth"``][``"fetchAccessToken"``] |
| `origin` | `Config`[``"oAuth"``][``"origin"``] |
| `parseRedirectUrlParams?` | `Config`[``"oAuth"``][``"parseRedirectUrlParams"``] |
| `processTokens?` | `Config`[``"oAuth"``][``"processTokens"``] |
| `redirectPathname` | `Config`[``"oAuth"``][``"redirectPathname"``] |
| `validateRedirectUrl?` | `Config`[``"oAuth"``][``"validateRedirectUrl"``] |

#### Defined in

[types/index.ts:289](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L289)

___

### selector

• **selector**: `Config`[``"selector"``]

This function must return petrus reducer from your application root state,
so you can set it on nested level or on different path.

**`default`** (state) => state.auth

#### Defined in

[types/index.ts:282](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L282)

___

### tokens

• `Optional` **tokens**: `Partial`<`Config`[``"tokens"``]\>

#### Defined in

[types/index.ts:300](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L300)
