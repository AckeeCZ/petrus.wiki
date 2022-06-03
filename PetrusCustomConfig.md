# Interface: PetrusCustomConfig<User, Credentials, Config\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `User` | extends [`PetrusUser`](../wiki/Exports#petrususer) = [`PetrusUser`](../wiki/Exports#petrususer) |
| `Credentials` | extends [`PetrusCredentials`](../wiki/Exports#petruscredentials) = [`PetrusCredentials`](../wiki/Exports#petruscredentials) |
| `Config` | extends [`PetrusConfig`](../wiki/PetrusConfig)<`User`, `Credentials`\> = [`PetrusConfig`](../wiki/PetrusConfig)<`User`, `Credentials`\> |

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

[src/types/index.ts:290](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L290)

___

### initialState

• `Optional` **initialState**: `Partial`<[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`User`\>\>

Initial state of the `entities` reducer.

#### Defined in

[src/types/index.ts:288](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L288)

___

### logger

• `Optional` **logger**: `Config`[``"logger"``]

**`default`** Console

#### Defined in

[src/types/index.ts:270](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L270)

___

### mapStorageDriverToTokensPersistence

• `Optional` **mapStorageDriverToTokensPersistence**: `Partial`<`Record`<[`TokensPersistence`](../wiki/TokensPersistence), [`StorageDriver`](../wiki/Exports#storagedriver)\>\>

Set a custom storage driver for a given `TokensPersistence`.

#### Defined in

[src/types/index.ts:295](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L295)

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

[src/types/index.ts:272](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L272)

___

### selector

• **selector**: `Config`[``"selector"``]

This function must return petrus reducer from your application root state,
so you can set it on nested level or on different path.

**`default`** (state) => state.auth

#### Defined in

[src/types/index.ts:265](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L265)

___

### tokens

• `Optional` **tokens**: `Partial`<`Config`[``"tokens"``]\>

#### Defined in

[src/types/index.ts:283](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L283)
