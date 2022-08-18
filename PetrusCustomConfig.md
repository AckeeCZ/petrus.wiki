# Interface: PetrusCustomConfig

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

• **handlers**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `authenticate?` | (`credentails`: `void`) => `HandlerReturnValue`<{ `tokens`: [`Tokens`](../wiki/Tokens) ; `user?`: `any`  }\> |
| `getAuthUser` | (`tokens`: [`Tokens`](../wiki/Tokens)) => `any` |
| `refreshTokens` | (`tokens`: `Required`<[`Tokens`](../wiki/Tokens)\>) => `HandlerReturnValue`<[`Tokens`](../wiki/Tokens)\> |

#### Defined in

[src/types/index.ts:319](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L319)

___

### initialState

• `Optional` **initialState**: `Partial`<[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)\>

Initial state of the `entities` reducer.

#### Defined in

[src/types/index.ts:317](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L317)

___

### logger

• `Optional` **logger**: [`PetrusLogger`](../wiki/Exports#petruslogger)

**`default`** Console

#### Defined in

[src/types/index.ts:299](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L299)

___

### mapStorageDriverToTokensPersistence

• `Optional` **mapStorageDriverToTokensPersistence**: `Partial`<`Record`<[`TokensPersistence`](../wiki/TokensPersistence), `StorageDriver`\>\>

Set a custom storage driver for a given `TokensPersistence`.

#### Defined in

[src/types/index.ts:324](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L324)

___

### oAuth

• `Optional` **oAuth**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `enforceAccessTokenScheme?` | (`searchParams`: `Record`<`string`, `any`\>) => `HandlerReturnValue`<{ `expiration?`: ``null`` \| `string` ; `token`: `string`  }\> |
| `enforceRefreshTokenScheme?` | (`searchParams`: `Record`<`string`, `any`\>) => `HandlerReturnValue`<`undefined` \| { `token`: `string`  }\> |
| `fetchAccessToken?` | (`searchParams`: `Record`<`string`, `any`\>) => `HandlerReturnValue`<{ `accessToken`: `string` ; `expiresIn?`: `string` \| `number` ; `refreshToken?`: `string`  }\> \| () => `void` |
| `origin` | `string` |
| `parseRedirectUrlParams?` | (`location`: `Location`) => `HandlerReturnValue`<`Record`<`string`, `any`\>\> |
| `processTokens?` | (`accessToken`: { `expiration?`: ``null`` \| `string` ; `token`: `string`  }, `refreshToken`: `undefined` \| { `token`: `string`  }) => `HandlerReturnValue`<``null`` \| [`Tokens`](../wiki/Tokens)\> |
| `redirectPathname` | `string` |
| `validateRedirectUrl?` | (`oAuth`: { `enabled`: `boolean` ; `fetchAccessToken`: (`searchParams`: `Record`<`string`, `any`\>) => `HandlerReturnValue`<{ `accessToken`: `string` ; `expiresIn?`: `string` \| `number` ; `refreshToken?`: `string`  }\> \| () => `void` ; `origin`: `string` ; `redirectPathname`: `string` ; `enforceAccessTokenScheme`: (`searchParams`: `Record`<`string`, `any`\>) => `HandlerReturnValue`<{ `expiration?`: ``null`` \| `string` ; `token`: `string`  }\> ; `enforceRefreshTokenScheme`: (`searchParams`: `Record`<`string`, `any`\>) => `HandlerReturnValue`<`undefined` \| { `token`: `string`  }\> ; `parseRedirectUrlParams`: (`location`: `Location`) => `HandlerReturnValue`<`Record`<`string`, `any`\>\> ; `processTokens`: (`accessToken`: { `expiration?`: ``null`` \| `string` ; `token`: `string`  }, `refreshToken`: `undefined` \| { `token`: `string`  }) => `HandlerReturnValue`<``null`` \| [`Tokens`](../wiki/Tokens)\> ; `validateRedirectUrl`: (`oAuth`: { enabled: boolean; origin: string; redirectPathname: string; validateRedirectUrl: (oAuth: ..., location: Location) =\> boolean; parseRedirectUrlParams: (location: Location) =\> HandlerReturnValue<...\>; fetchAccessToken: ((searchParams: Record<...\>) =\> HandlerReturnValue<...\>) \| (() =\> void); enforceAccessTokenScheme:..., `location`: `Location`) => `boolean`  }, `location`: `Location`) => `boolean` |

#### Defined in

[src/types/index.ts:301](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L301)

___

### selector

• **selector**: (`state`: `any`) => `CombinedState`<`Object`\>

#### Type declaration

▸ (`state`): `CombinedState`<`Object`\>

This function must return petrus reducer from your application root state,
so you can set it on nested level or on different path.

**`default`** (state) => state.auth

##### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `any` |

##### Returns

`CombinedState`<`Object`\>

#### Defined in

[src/types/index.ts:294](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L294)

___

### tokens

• `Optional` **tokens**: `Partial`<{ `applyAccessTokenExternally`: `boolean` ; `autoStartTokensRetrieval`: `boolean` ; `checkTokenExpirationOnTabFocus`: `boolean` ; `minRequiredExpiration`: `number` ; `requestDurationEstimate`: `number`  }\>

#### Defined in

[src/types/index.ts:312](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L312)
