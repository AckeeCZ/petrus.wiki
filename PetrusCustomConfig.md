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

[types/index.ts:304](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L304)

___

### initialState

• `Optional` **initialState**: `Partial`<[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)\>

Initial state of the `entities` reducer.

#### Defined in

[types/index.ts:302](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L302)

___

### logger

• `Optional` **logger**: `Config`[``"logger"``]

**`default`** Console

#### Defined in

[types/index.ts:284](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L284)

___

### mapStorageDriverToTokensPersistence

• `Optional` **mapStorageDriverToTokensPersistence**: `Partial`<`Record`<[`TokensPersistence`](../wiki/TokensPersistence), `StorageDriver`\>\>

Set a custom storage driver for a given `TokensPersistence`.

#### Defined in

[types/index.ts:309](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L309)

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

[types/index.ts:286](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L286)

___

### selector

• **selector**: `Config`[``"selector"``]

This function must return petrus reducer from your application root state,
so you can set it on nested level or on different path.

**`default`** (state) => state.auth

#### Defined in

[types/index.ts:279](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L279)

___

### tokens

• `Optional` **tokens**: `Partial`<`Config`[``"tokens"``]\>

#### Defined in

[types/index.ts:297](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L297)
