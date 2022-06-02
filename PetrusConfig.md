# Interface: PetrusConfig<User, Credentials, Logger\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `User` | extends [`PetrusUser`](../wiki/Exports#petrususer) = [`PetrusUser`](../wiki/Exports#petrususer) |
| `Credentials` | extends [`PetrusCredentials`](../wiki/Exports#petruscredentials) = [`PetrusCredentials`](../wiki/Exports#petruscredentials) |
| `Logger` | extends [`PetrusLogger`](../wiki/Exports#petruslogger) = [`PetrusLogger`](../wiki/Exports#petruslogger) |

## Table of contents

### Properties

- [handlers](../wiki/PetrusConfig#handlers)
- [initialized](../wiki/PetrusConfig#initialized)
- [logger](../wiki/PetrusConfig#logger)
- [mapStorageDriverToTokensPersistence](../wiki/PetrusConfig#mapstoragedrivertotokenspersistence)
- [oAuth](../wiki/PetrusConfig#oauth)
- [tokens](../wiki/PetrusConfig#tokens)

### Methods

- [selector](../wiki/PetrusConfig#selector)

## Properties

### handlers

• **handlers**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `authenticate?` | (`credentails`: `Credentials`) => [`HandlerReturnValue`](../wiki/Exports#handlerreturnvalue)<{ `tokens`: [`PetrusTokens`](../wiki/Exports#petrustokens) ; `user?`: ``null`` \| `User`  }\> |
| `getAuthUser` | (`tokens`: [`PetrusTokens`](../wiki/Exports#petrustokens)) => [`HandlerReturnValue`](../wiki/Exports#handlerreturnvalue)<`User`\> |
| `refreshTokens` | (`tokens`: `Required`<[`PetrusTokens`](../wiki/Exports#petrustokens)\>) => [`HandlerReturnValue`](../wiki/Exports#handlerreturnvalue)<[`PetrusTokens`](../wiki/Exports#petrustokens)\> |

#### Defined in

[src/types/index.ts:201](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L201)

___

### initialized

• **initialized**: `boolean`

#### Defined in

[src/types/index.ts:45](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L45)

___

### logger

• **logger**: `Logger`

#### Defined in

[src/types/index.ts:41](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L41)

___

### mapStorageDriverToTokensPersistence

• **mapStorageDriverToTokensPersistence**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `local` | { `get`: <Key\>(`key`: `Key`) => `Promise`<`any`\> ; `remove`: <Key\>(`key`: `Key`) => `Promise`<`void`\> ; `set`: <Key, Value\>(`key`: `Key`, `val`: `Value`) => `Promise`<`void` \| `IDBValidKey`\>  } |
| `local.get` | [object Object] |
| `local.remove` | [object Object] |
| `local.set` | [object Object] |
| `none` | { `get`: () => ``null`` ; `set`: () => `void` ; `remove`: <Key\>(`key`: `Key`) => `Promise`<`void`\>  } |
| `none.get` | () => ``null`` |
| `none.set` | () => `void` |
| `none.remove` | [object Object] |
| `session` | { `get`: <Key\>(`key`: `Key`) => `any` ; `remove`: <Key\>(`key`: `Key`) => `void` ; `set`: <Key, Value\>(`key`: `Key`, `values`: `Value`) => `void`  } |
| `session.get` | [object Object] |
| `session.remove` | [object Object] |
| `session.set` | [object Object] |

#### Defined in

[src/types/index.ts:221](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L221)

___

### oAuth

• **oAuth**: `Object`

## Implicit grant flow

**`example`**
```ts
import { configure } from '@ackee/petrus';

// Minimal required setup:
const { saga, reducer } = configure({
oAuth: {
origin: 'http://myapp.com',
},
handlers: {
refreshTokens,
getAuthUser,
},
});
```

## Web application flow

**`example`**
```ts
import { configure } from '@ackee/petrus';

// Minimal required setup:
const { saga, reducer } = configure({
oAuth: {
origin: 'http://myapp.com',
fetchAccessToken(searchParams) {
const { code } = searchParams;

// the actuall API request:
const { accessToken, refreshToken, expiresIn } = yield* api.get('...');

return {
accessToken,
refreshToken,
expiresIn,
};
},
},
handlers: {
refreshTokens,
getAuthUser,
},
});
```

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `enabled` | `boolean` | - |
| `fetchAccessToken` | (`searchParams`: `Record`<`string`, `any`\>) => [`HandlerReturnValue`](../wiki/Exports#handlerreturnvalue)<{ `accessToken`: `string` ; `expiresIn?`: `string` \| `number` ; `refreshToken?`: `string`  }\> \| () => `void` | This method is called after 'parseRedirectUrlParams', but only if those search params don't include `accessToken` property. |
| `origin` | `string` | Origin of your app: `window.location.origin`  **`default`** '' |
| `redirectPathname` | `string` | Pathname of redirect URL  **`default`** '/oauth/redirect' |
| `enforceAccessTokenScheme` | (`searchParams`: `Record`<`string`, `any`\>) => [`HandlerReturnValue`](../wiki/Exports#handlerreturnvalue)<{ `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\>\> | - It creates and `accessToken` object from provided `searchParams`. - This method is called when access token is available.  **`default`** 'src/modules/oAuth/config/enforceAccessTokenScheme' |
| `enforceRefreshTokenScheme` | (`searchParams`: `Record`<`string`, `any`\>) => [`HandlerReturnValue`](../wiki/Exports#handlerreturnvalue)<`undefined` \| { `token`: `string`  } & `Record`<`string`, `any`\>\> | - It creates and `refreshToken` object from provided `searchParams`. - This method is called when access token is available.  **`default`** 'src/modules/oAuth/config/enforceRefreshTokenScheme' |
| `parseRedirectUrlParams` | (`location`: `Location`) => [`HandlerReturnValue`](../wiki/Exports#handlerreturnvalue)<`Record`<`string`, `any`\>\> | Parse search params from URL. It must handle both `location.search` and `location.hash`: - `/oauth/redirect?access_token=123` - `/oauth/redirect#access_token=123`  **`default`** 'src/modules/oAuth/config/getSearchParams' |
| `processTokens` | (`accessToken`: { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\>, `refreshToken`: `undefined` \| { `token`: `string`  } & `Record`<`string`, `any`\>) => [`HandlerReturnValue`](../wiki/Exports#handlerreturnvalue)<``null`` \| [`PetrusTokens`](../wiki/Exports#petrustokens)\> | This is final OAuth method in this custom flow that combines the results of `enforceAccessTokenScheme` and `enforceRefreshTokenScheme` to the `PetrusTokens` object or `null` if accessToken isn't available (for example due to authentication error).  **`default`** 'src/modules/oAuth/config/processTokens' |
| `validateRedirectUrl` | (`oAuth`: { enabled: boolean; origin: string; redirectPathname: string; validateRedirectUrl: (oAuth: ..., location: Location) =\> boolean; parseRedirectUrlParams: (location: Location) =\> HandlerReturnValue<...\>; fetchAccessToken: ((searchParams: Record<...\>) =\> HandlerReturnValue<...\>) \| (() =\> void); enforceAccessTokenScheme:..., `location`: `Location`) => `boolean` | Validate the current URL on initialization, if the URL is valid, the 'parseRedirectUrlParams' method is called.  **`default`** 'src/modules/oAuth/config/validateRedirectUrl' |

#### Defined in

[src/types/index.ts:95](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L95)

___

### tokens

• **tokens**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `applyAccessTokenExternally` | `boolean` | If true, anytime valid non-expired tokens becomes available the `applyAccessTokenRequest` is dispatch. Until the `applyAccessTokenResolve` is dispatched by any external service, the auth. flow is paused. This gives you the option to do something with access token externally, e.g. injected to the Authorization header.  **`default`** false  **`deprecated`** |
| `autoStartTokensRetrieval` | `boolean` | If `false`, petrus won't start tokens retrieval saga automatically but it's up to you to call the `retrieveTokens` saga. By calling `retrieveTokens` saga, petrus starts the authentication flow. Either it signs-in user with avail. access token or it won't if the access token is expired and couldn't be refreshed.  **`default`** true |
| `checkTokenExpirationOnTabFocus` | `boolean` | Check if access token is expired when document visibility changes from 'hidden' to 'visibile'. And if it's expired, then refresh access token.  **`default`** true |
| `minRequiredExpiration` | `number` | **`default`** 60_000 // 1 minute |
| `requestDurationEstimate` | `number` | Refresh tokens `${requestDurationEstimate}`ms before token expires.  **`default`** 500 // ms |

#### Defined in

[src/types/index.ts:164](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L164)

## Methods

### selector

▸ **selector**<`AppState`\>(`state`): `CombinedState`<`Object`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `AppState` | extends `Record`<`string`, `any`\> = `Record`<`string`, `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `AppState` |

#### Returns

`CombinedState`<`Object`\>

#### Defined in

[src/types/index.ts:43](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L43)
