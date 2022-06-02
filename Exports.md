# @ackee/petrus - v5.3.6

## Table of contents

### Enumerations

- [ApiKeys](../wiki/ApiKeys)
- [AuthSession](../wiki/AuthSession)
- [FlowType](../wiki/FlowType)
- [TokensPersistence](../wiki/TokensPersistence)

### Interfaces

- [AuthenticatedProps](../wiki/AuthenticatedProps)
- [PetrusConfig](../wiki/PetrusConfig)
- [PetrusCustomConfig](../wiki/PetrusCustomConfig)
- [PetrusEntitiesState](../wiki/PetrusEntitiesState)

### Type Aliases

- [DefaultFn](../wiki/Exports#defaultfn)
- [HandlerReturnValue](../wiki/Exports#handlerreturnvalue)
- [PetrusCredentials](../wiki/Exports#petruscredentials)
- [PetrusLogger](../wiki/Exports#petruslogger)
- [PetrusOAuth](../wiki/Exports#petrusoauth)
- [PetrusTokens](../wiki/Exports#petrustokens)
- [PetrusUser](../wiki/Exports#petrususer)
- [RefreshTokensRequestPayload](../wiki/Exports#refreshtokensrequestpayload)
- [StorageDriver](../wiki/Exports#storagedriver)

### Variables

- [ACCESS\_TOKEN\_AVAILABLE](../wiki/Exports#access_token_available)
- [ACCESS\_TOKEN\_UNAVAILABLE](../wiki/Exports#access_token_unavailable)
- [ACTION\_PREFIX](../wiki/Exports#action_prefix)
- [APPLY\_ACCESS\_TOKEN\_REQUEST](../wiki/Exports#apply_access_token_request)
- [AUTH\_SESSION\_END](../wiki/Exports#auth_session_end)
- [AUTH\_SESSION\_PAUSE](../wiki/Exports#auth_session_pause)
- [AUTH\_SESSION\_RESUME](../wiki/Exports#auth_session_resume)
- [AUTH\_SESSION\_START](../wiki/Exports#auth_session_start)
- [LOGIN\_FAILURE](../wiki/Exports#login_failure)
- [LOGIN\_SUCCESS](../wiki/Exports#login_success)
- [RETRIEVE\_TOKENS\_REQUEST](../wiki/Exports#retrieve_tokens_request)
- [RETRIEVE\_TOKENS\_RESOLVE](../wiki/Exports#retrieve_tokens_resolve)
- [UNAPPLY\_ACCESS\_TOKEN\_REQUEST](../wiki/Exports#unapply_access_token_request)
- [accessTokenAvailable](../wiki/Exports#accesstokenavailable)
- [accessTokenSelector](../wiki/Exports#accesstokenselector)
- [accessTokenUnavailable](../wiki/Exports#accesstokenunavailable)
- [applyAccessTokenRequest](../wiki/Exports#applyaccesstokenrequest)
- [applyAccessTokenResolve](../wiki/Exports#applyaccesstokenresolve)
- [authSessionEnd](../wiki/Exports#authsessionend)
- [authSessionPause](../wiki/Exports#authsessionpause)
- [authSessionResume](../wiki/Exports#authsessionresume)
- [authSessionStart](../wiki/Exports#authsessionstart)
- [checkAccessTokenExpiration](../wiki/Exports#checkaccesstokenexpiration)
- [login](../wiki/Exports#login)
- [loginRequest](../wiki/Exports#loginrequest)
- [logout](../wiki/Exports#logout)
- [logoutRequest](../wiki/Exports#logoutrequest)
- [retrieveTokensRequest](../wiki/Exports#retrievetokensrequest)
- [retrieveTokensResolve](../wiki/Exports#retrievetokensresolve)
- [setTokensPersistence](../wiki/Exports#settokenspersistence)
- [setUserWithTokens](../wiki/Exports#setuserwithtokens)
- [storageDrivers](../wiki/Exports#storagedrivers)
- [terminate](../wiki/Exports#terminate)
- [tokensPersistenceSelector](../wiki/Exports#tokenspersistenceselector)
- [tokensSelector](../wiki/Exports#tokensselector)
- [unapplyAccessTokenRequest](../wiki/Exports#unapplyaccesstokenrequest)
- [unapplyAccessTokenResolve](../wiki/Exports#unapplyaccesstokenresolve)

### Functions

- [Authenticated](../wiki/Exports#authenticated)
- [apiSelector](../wiki/Exports#apiselector)
- [authorizable](../wiki/Exports#authorizable)
- [configure](../wiki/Exports#configure)
- [createExpirationDate](../wiki/Exports#createexpirationdate)
- [entitiesSelector](../wiki/Exports#entitiesselector)
- [getAccessToken](../wiki/Exports#getaccesstoken)
- [getAuthStateChannel](../wiki/Exports#getauthstatechannel)
- [retrieveTokens](../wiki/Exports#retrievetokens)
- [useAuthenticated](../wiki/Exports#useauthenticated)
- [withAuthSession](../wiki/Exports#withauthsession)

## Type Aliases

### DefaultFn

Ƭ **DefaultFn**: (...`args`: `any`[]) => `any`

#### Type declaration

▸ (...`args`): `any`

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

##### Returns

`any`

#### Defined in

[src/types/helpers.ts:1](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/helpers.ts#L1)

___

### HandlerReturnValue

Ƭ **HandlerReturnValue**<`R`\>: `R` \| `Promise`<`R`\> \| `Generator`<`unknown`, `R`\>

#### Type parameters

| Name |
| :------ |
| `R` |

#### Defined in

[src/types/helpers.ts:3](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/helpers.ts#L3)

___

### PetrusCredentials

Ƭ **PetrusCredentials**: `any`

#### Defined in

[src/types/index.ts:16](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L16)

___

### PetrusLogger

Ƭ **PetrusLogger**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `error` | `Console`[``"error"``] |

#### Defined in

[src/types/index.ts:10](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L10)

___

### PetrusOAuth

Ƭ **PetrusOAuth**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `searchParams` | `Record`<`string`, `any`\> |

#### Defined in

[src/types/index.ts:32](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L32)

___

### PetrusTokens

Ƭ **PetrusTokens**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `accessToken` | { `expiration?`: `string` \| ``null`` ; `token`: `string`  } & `Record`<`string`, `any`\> |
| `refreshToken?` | { `token`: `string`  } & `Record`<`string`, `any`\> |

#### Defined in

[src/types/index.ts:18](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L18)

___

### PetrusUser

Ƭ **PetrusUser**: `any`

#### Defined in

[src/types/index.ts:14](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/types/index.ts#L14)

___

### RefreshTokensRequestPayload

Ƭ **RefreshTokensRequestPayload**: [`PetrusTokens`](../wiki/Exports#petrustokens) \| `undefined`

#### Defined in

[src/modules/tokens/modules/refreshment/actions/refreshTokens.ts:7](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/tokens/modules/refreshment/actions/refreshTokens.ts#L7)

___

### StorageDriver

Ƭ **StorageDriver**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `get` | <Key, Value\>(`k`: `Key`) => [`HandlerReturnValue`](../wiki/Exports#handlerreturnvalue)<`void` \| `Value`\> |
| `remove` | <Key\>(`k`: `Key`) => [`HandlerReturnValue`](../wiki/Exports#handlerreturnvalue)<`void`\> |
| `set` | <Key, Value\>(`k`: `Key`, `v`: `Value`) => [`HandlerReturnValue`](../wiki/Exports#handlerreturnvalue)<`void`\> |

#### Defined in

[src/config/types.ts:3](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/config/types.ts#L3)

## Variables

### ACCESS\_TOKEN\_AVAILABLE

• `Const` **ACCESS\_TOKEN\_AVAILABLE**: ``"@@petrus/ACCESS_TOKEN_AVAILABLE"``

**`deprecated`** use `accessTokenAvailable.type`

#### Defined in

[src/index.ts:66](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L66)

___

### ACCESS\_TOKEN\_UNAVAILABLE

• `Const` **ACCESS\_TOKEN\_UNAVAILABLE**: ``"@@petrus/ACCESS_TOKEN_UNAVAILABLE"``

**`deprecated`** use `accessTokenUnavailable.type`

#### Defined in

[src/index.ts:71](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L71)

___

### ACTION\_PREFIX

• `Const` **ACTION\_PREFIX**: ``"@@petrus/"``

#### Defined in

[src/constants/index.ts:21](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/constants/index.ts#L21)

___

### APPLY\_ACCESS\_TOKEN\_REQUEST

• `Const` **APPLY\_ACCESS\_TOKEN\_REQUEST**: ``"@@petrus/APPLY_ACCESS_TOKEN_REQUEST"``

**`deprecated`** use `applyAccessTokenRequest.type`

#### Defined in

[src/index.ts:76](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L76)

___

### AUTH\_SESSION\_END

• `Const` **AUTH\_SESSION\_END**: ``"@@petrus/AUTH_SESSION_END"``

**`deprecated`** use `authSessionEnd.type`

#### Defined in

[src/index.ts:51](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L51)

___

### AUTH\_SESSION\_PAUSE

• `Const` **AUTH\_SESSION\_PAUSE**: ``"@@petrus/AUTH_SESSION_PAUSE"``

**`deprecated`** use `authSessionPause.type`

#### Defined in

[src/index.ts:56](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L56)

___

### AUTH\_SESSION\_RESUME

• `Const` **AUTH\_SESSION\_RESUME**: ``"@@petrus/AUTH_SESSION_RESUME"``

**`deprecated`** use `authSessionResume.type`

#### Defined in

[src/index.ts:61](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L61)

___

### AUTH\_SESSION\_START

• `Const` **AUTH\_SESSION\_START**: ``"@@petrus/AUTH_SESSION_START"``

**`deprecated`** use `authSessionStart.type`

#### Defined in

[src/index.ts:46](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L46)

___

### LOGIN\_FAILURE

• `Const` **LOGIN\_FAILURE**: ``"@@petrus/LOGIN_FAILURE"``

**`deprecated`** use `login.failure.type`

#### Defined in

[src/index.ts:41](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L41)

___

### LOGIN\_SUCCESS

• `Const` **LOGIN\_SUCCESS**: ``"@@petrus/LOGIN_SUCCESS"``

**`deprecated`** use `login.success.type`

#### Defined in

[src/index.ts:36](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L36)

___

### RETRIEVE\_TOKENS\_REQUEST

• `Const` **RETRIEVE\_TOKENS\_REQUEST**: ``"@@petrus/RETRIEVE_TOKENS_REQUEST"``

**`deprecated`** use `retrieveTokensRequest.type`

#### Defined in

[src/index.ts:86](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L86)

___

### RETRIEVE\_TOKENS\_RESOLVE

• `Const` **RETRIEVE\_TOKENS\_RESOLVE**: ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``

**`deprecated`** use `retrieveTokensResolve.type`

#### Defined in

[src/index.ts:91](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L91)

___

### UNAPPLY\_ACCESS\_TOKEN\_REQUEST

• `Const` **UNAPPLY\_ACCESS\_TOKEN\_REQUEST**: ``"@@petrus/UNAPPLY_ACCESS_TOKEN_REQUEST"``

**`deprecated`** use `unapplyAccessTokenRequest.type`

#### Defined in

[src/index.ts:81](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L81)

___

### accessTokenAvailable

• `Const` **accessTokenAvailable**: `ActionCreatorWithPayload`<{ `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\>, ``"@@petrus/ACCESS_TOKEN_AVAILABLE"``\>

#### Defined in

[src/services/actions/accessTokenAvailability.ts:10](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/actions/accessTokenAvailability.ts#L10)

___

### accessTokenSelector

• `Const` **accessTokenSelector**: (`state`: `never`, ...`params`: []) => ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & `OutputSelectorFields`<(...`args`: [``null`` \| [`PetrusTokens`](../wiki/Exports#petrustokens)]) => { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & { `clearCache`: () => `void`  }\> & { `clearCache`: () => `void`  }

#### Defined in

[src/services/selectors/tokens.ts:8](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/selectors/tokens.ts#L8)

___

### accessTokenUnavailable

• `Const` **accessTokenUnavailable**: `ActionCreatorWithoutPayload`<``"@@petrus/ACCESS_TOKEN_UNAVAILABLE"``\>

#### Defined in

[src/services/actions/accessTokenAvailability.ts:14](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/actions/accessTokenAvailability.ts#L14)

___

### applyAccessTokenRequest

• `Const` **applyAccessTokenRequest**: `ActionCreatorWithPayload`<{ `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\>, ``"@@petrus/APPLY_ACCESS_TOKEN_REQUEST"``\>

#### Defined in

[src/modules/tokens/modules/external/actions/applyAccessToken.ts:12](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/tokens/modules/external/actions/applyAccessToken.ts#L12)

___

### applyAccessTokenResolve

• `Const` **applyAccessTokenResolve**: `ActionCreatorWithoutPayload`<``"@@petrus/APPLY_ACCESS_TOKEN_RESOLVE"``\>

#### Defined in

[src/modules/tokens/modules/external/actions/applyAccessToken.ts:17](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/tokens/modules/external/actions/applyAccessToken.ts#L17)

___

### authSessionEnd

• `Const` **authSessionEnd**: `ActionCreatorWithoutPayload`<``"@@petrus/AUTH_SESSION_END"``\>

#### Defined in

[src/services/actions/authSession.ts:13](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/actions/authSession.ts#L13)

___

### authSessionPause

• `Const` **authSessionPause**: `ActionCreatorWithoutPayload`<``"@@petrus/AUTH_SESSION_PAUSE"``\>

#### Defined in

[src/services/actions/authSession.ts:15](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/actions/authSession.ts#L15)

___

### authSessionResume

• `Const` **authSessionResume**: `ActionCreatorWithoutPayload`<``"@@petrus/AUTH_SESSION_RESUME"``\>

#### Defined in

[src/services/actions/authSession.ts:17](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/actions/authSession.ts#L17)

___

### authSessionStart

• `Const` **authSessionStart**: `ActionCreatorWithoutPayload`<``"@@petrus/AUTH_SESSION_START"``\>

#### Defined in

[src/services/actions/authSession.ts:11](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/actions/authSession.ts#L11)

___

### checkAccessTokenExpiration

• `Const` **checkAccessTokenExpiration**: `ActionCreatorWithoutPayload`<``"@@petrus/CHECK_ACCESS_TOKEN_EXPIRATION"``\>

#### Defined in

[src/modules/tokens/modules/refreshment/actions/general.ts:8](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/tokens/modules/refreshment/actions/general.ts#L8)

___

### login

• `Const` **login**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `cancel` | `ActionCreatorWithoutPayload`<``"@@petrus/LOGIN_CANCEL"``\> |
| `failure` | `ActionCreatorWithPayload`<`Error`, ``"@@petrus/LOGIN_FAILURE"``\> |
| `request` | `ActionCreatorWithPayload`<`any`, ``"@@petrus/LOGIN_REQUEST"``\> |
| `reset` | `ActionCreatorWithoutPayload`<``"@@petrus/LOGIN_RESET"``\> |
| `success` | `ActionCreatorWithoutPayload`<``"@@petrus/LOGIN_SUCCESS"``\> |
| `types` | { `CANCEL`: ``"@@petrus/LOGIN_CANCEL"`` ; `FAILURE`: ``"@@petrus/LOGIN_FAILURE"`` ; `REQUEST`: ``"@@petrus/LOGIN_REQUEST"`` ; `RESET`: ``"@@petrus/LOGIN_RESET"`` ; `SUCCESS`: ``"@@petrus/LOGIN_SUCCESS"``  } |
| `types.CANCEL` | ``"@@petrus/LOGIN_CANCEL"`` |
| `types.FAILURE` | ``"@@petrus/LOGIN_FAILURE"`` |
| `types.REQUEST` | ``"@@petrus/LOGIN_REQUEST"`` |
| `types.RESET` | ``"@@petrus/LOGIN_RESET"`` |
| `types.SUCCESS` | ``"@@petrus/LOGIN_SUCCESS"`` |

#### Defined in

[src/modules/auth-session/actions/login.ts:13](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/auth-session/actions/login.ts#L13)

___

### loginRequest

• `Const` **loginRequest**: `ActionCreatorWithPayload`<`any`, ``"@@petrus/LOGIN_REQUEST"``\> = `login.request`

**`deprecated`** use `login.request`

#### Defined in

[src/index.ts:31](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L31)

___

### logout

• `Const` **logout**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `cancel` | `ActionCreatorWithoutPayload`<``"@@petrus/LOGOUT_CANCEL"``\> |
| `failure` | `ActionCreatorWithPayload`<`Error`, ``"@@petrus/LOGOUT_FAILURE"``\> |
| `request` | `ActionCreatorWithoutPayload`<``"@@petrus/LOGOUT_REQUEST"``\> |
| `reset` | `ActionCreatorWithoutPayload`<``"@@petrus/LOGOUT_RESET"``\> |
| `success` | `ActionCreatorWithoutPayload`<``"@@petrus/LOGOUT_SUCCESS"``\> |
| `types` | { `CANCEL`: ``"@@petrus/LOGOUT_CANCEL"`` ; `FAILURE`: ``"@@petrus/LOGOUT_FAILURE"`` ; `REQUEST`: ``"@@petrus/LOGOUT_REQUEST"`` ; `RESET`: ``"@@petrus/LOGOUT_RESET"`` ; `SUCCESS`: ``"@@petrus/LOGOUT_SUCCESS"``  } |
| `types.CANCEL` | ``"@@petrus/LOGOUT_CANCEL"`` |
| `types.FAILURE` | ``"@@petrus/LOGOUT_FAILURE"`` |
| `types.REQUEST` | ``"@@petrus/LOGOUT_REQUEST"`` |
| `types.RESET` | ``"@@petrus/LOGOUT_RESET"`` |
| `types.SUCCESS` | ``"@@petrus/LOGOUT_SUCCESS"`` |

#### Defined in

[src/modules/auth-session/actions/logout.ts:12](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/auth-session/actions/logout.ts#L12)

___

### logoutRequest

• `Const` **logoutRequest**: `ActionCreatorWithoutPayload`<``"@@petrus/LOGOUT_REQUEST"``\> = `logout.request`

**`deprecated`** use `logout.request`

#### Defined in

[src/index.ts:26](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/index.ts#L26)

___

### retrieveTokensRequest

• `Const` **retrieveTokensRequest**: `ActionCreatorWithoutPayload`<``"@@petrus/RETRIEVE_TOKENS_REQUEST"``\>

#### Defined in

[src/modules/tokens/modules/retrieval/actions/index.ts:9](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/tokens/modules/retrieval/actions/index.ts#L9)

___

### retrieveTokensResolve

• `Const` **retrieveTokensResolve**: `ActionCreatorWithPayload`<`boolean`, ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``\>

#### Defined in

[src/modules/tokens/modules/retrieval/actions/index.ts:13](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/tokens/modules/retrieval/actions/index.ts#L13)

___

### setTokensPersistence

• `Const` **setTokensPersistence**: `ActionCreatorWithPayload`<[`TokensPersistence`](../wiki/TokensPersistence), ``"@@petrus/SET_TOKENS_PERSISTENCE"``\>

#### Defined in

[src/modules/tokens/modules/storage/actions/index.ts:9](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/tokens/modules/storage/actions/index.ts#L9)

___

### setUserWithTokens

• `Const` **setUserWithTokens**: `ActionCreatorWithPreparedPayload`<[user: any, tokens: PetrusTokens], { `tokens`: [`PetrusTokens`](../wiki/Exports#petrustokens) ; `user`: `any`  }, ``"@@petrus/SET_USER_WITH_TOKENS"``, `never`, `never`\>

#### Defined in

[src/modules/auth-session/actions/setUserWithTokens.ts:5](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/auth-session/actions/setUserWithTokens.ts#L5)

___

### storageDrivers

• `Const` **storageDrivers**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `indexedDB` | { `get`: <Key\>(`key`: `Key`) => `Promise`<`any`\> ; `remove`: <Key\>(`key`: `Key`) => `Promise`<`void`\> ; `set`: <Key, Value\>(`key`: `Key`, `val`: `Value`) => `Promise`<`void` \| `IDBValidKey`\>  } |
| `indexedDB.get` | [object Object] |
| `indexedDB.remove` | [object Object] |
| `indexedDB.set` | [object Object] |
| `resetStorage` | { `get`: () => ``null`` ; `set`: () => `void` ; `remove`: <Key\>(`key`: `Key`) => `Promise`<`void`\>  } |
| `resetStorage.get` | () => ``null`` |
| `resetStorage.set` | () => `void` |
| `resetStorage.remove` | [object Object] |
| `sessionStorage` | { `get`: <Key\>(`key`: `Key`) => `any` ; `remove`: <Key\>(`key`: `Key`) => `void` ; `set`: <Key, Value\>(`key`: `Key`, `values`: `Value`) => `void`  } |
| `sessionStorage.get` | [object Object] |
| `sessionStorage.remove` | [object Object] |
| `sessionStorage.set` | [object Object] |

#### Defined in

[src/config/index.ts:5](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/config/index.ts#L5)

___

### terminate

• `Const` **terminate**: `ActionCreatorWithoutPayload`<``"@@petrus/TERMINATE"``\>

#### Defined in

[src/services/actions/control.ts:8](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/actions/control.ts#L8)

___

### tokensPersistenceSelector

• `Const` **tokensPersistenceSelector**: (`state`: {}, ...`params`: []) => [`TokensPersistence`](../wiki/TokensPersistence) & `OutputSelectorFields`<(...`args`: [[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`unknown`\>]) => [`NONE`](../wiki/TokensPersistence#none) & { `clearCache`: () => `void`  } & [`LOCAL`](../wiki/TokensPersistence#local) & { `clearCache`: () => `void`  } & [`SESSION`](../wiki/TokensPersistence#session) & { `clearCache`: () => `void`  }\> & { `clearCache`: () => `void`  }

#### Defined in

[src/services/selectors/tokens.ts:6](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/selectors/tokens.ts#L6)

___

### tokensSelector

• `Const` **tokensSelector**: (`state`: {}, ...`params`: []) => ``null`` \| [`PetrusTokens`](../wiki/Exports#petrustokens) & `OutputSelectorFields`<(...`args`: [[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`unknown`\>]) => [`PetrusTokens`](../wiki/Exports#petrustokens) & { `clearCache`: () => `void`  }\> & { `clearCache`: () => `void`  }

#### Defined in

[src/services/selectors/tokens.ts:4](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/selectors/tokens.ts#L4)

___

### unapplyAccessTokenRequest

• `Const` **unapplyAccessTokenRequest**: `ActionCreatorWithoutPayload`<``"@@petrus/UNAPPLY_ACCESS_TOKEN_REQUEST"``\>

#### Defined in

[src/modules/tokens/modules/external/actions/applyAccessToken.ts:21](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/tokens/modules/external/actions/applyAccessToken.ts#L21)

___

### unapplyAccessTokenResolve

• `Const` **unapplyAccessTokenResolve**: `ActionCreatorWithoutPayload`<``"@@petrus/UNAPPLY_ACCESS_TOKEN_RESOLVE"``\>

#### Defined in

[src/modules/tokens/modules/external/actions/applyAccessToken.ts:25](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/tokens/modules/external/actions/applyAccessToken.ts#L25)

## Functions

### Authenticated

▸ **Authenticated**(`__namedParameters`): ``null`` \| `Element`

#### Parameters

| Name | Type |
| :------ | :------ |
| `__namedParameters` | [`AuthenticatedProps`](../wiki/AuthenticatedProps) |

#### Returns

``null`` \| `Element`

#### Defined in

[src/components/Authenticated/Authenticated.tsx:13](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/components/Authenticated/Authenticated.tsx#L13)

___

### apiSelector

▸ **apiSelector**<`AppState`\>(`state`, `apiKey`): `ApiState`

#### Type parameters

| Name |
| :------ |
| `AppState` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `AppState` |
| `apiKey` | [`ApiKeys`](../wiki/ApiKeys) |

#### Returns

`ApiState`

#### Defined in

[src/services/selectors/api.ts:4](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/selectors/api.ts#L4)

___

### authorizable

▸ **authorizable**(`AuthorizableComponent`, `Firewall`, `Loader?`): (`props`: `any`) => `Element`

Use `Authenticated` component instead.

**`deprecated`**

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `AuthorizableComponent` | `any` | `undefined` |
| `Firewall` | `any` | `undefined` |
| `Loader` | () => `Element` | `MockAppLoader` |

#### Returns

`fn`

▸ (`props`): `Element`

##### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `any` |

##### Returns

`Element`

| Name | Type |
| :------ | :------ |
| `displayName` | `string` |

#### Defined in

[src/HOC/authorizable.jsx:12](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/HOC/authorizable.jsx#L12)

___

### configure

▸ **configure**<`User`, `Credentials`, `AppState`\>(`customConfig`): `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `User` | extends `unknown` = `any` |
| `Credentials` | extends `unknown` = `any` |
| `AppState` | extends `Record`<`string`, `any`\> = `Record`<`string`, `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `customConfig` | [`PetrusCustomConfig`](../wiki/PetrusCustomConfig)<`User`, `Credentials`, [`PetrusConfig`](../wiki/PetrusConfig)<`User`, `Credentials`, [`PetrusLogger`](../wiki/Exports#petruslogger)\>\> |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `reducer` | `Reducer`<`CombinedState`<`Object`\>, `AnyAction`\> |
| `saga` | () => `Generator`<`TakeEffect` \| `CancelEffect` \| `ForkEffect`<`Generator`<`AllEffect`<`Generator`<`AllEffect`<`Generator`<`any`, `void`, `any`\>\>, `void`, `unknown`\> \| `Generator`<`AllEffect`<``false`` \| `Generator`<`AllEffect`<`Generator`<`TakeEffect` \| `CancelEffect` \| `ForkEffect`<`void`\>, `void`, `Task`\>\>, `void`, `unknown`\> \| `Generator`<`PutEffect`<{ `payload`: `undefined` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_REQUEST"``  }\> \| `Generator`<``null`` \| `void` \| `Record`<`string`, `any`\>, `boolean`, `never`\> \| `PutEffect`<{ `payload`: `boolean` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``  }\>, `void`, `boolean`\>\>, `void`, `unknown`\>\>, `void`, `unknown`\>\>, `void`, `Task`\> |

#### Defined in

[src/configure/index.ts:11](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/configure/index.ts#L11)

___

### createExpirationDate

▸ **createExpirationDate**(`expiresIn`): ``null`` \| `string`

creates an access token expiration date from expiration timeout value

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `expiresIn` | `undefined` \| ``null`` \| `string` \| `number` | **value** in **ms** when access token expires |

#### Returns

``null`` \| `string`

Access token expiration **date** in ISO string format.

#### Defined in

[src/modules/oAuth/utils/createExpirationDate.ts:6](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/oAuth/utils/createExpirationDate.ts#L6)

___

### entitiesSelector

▸ **entitiesSelector**<`AppState`, `User`\>(`state`): [`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`User`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `AppState` | `AppState` |
| `User` | extends `unknown` = `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `AppState` |

#### Returns

[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`User`\>

#### Defined in

[src/services/selectors/entities.ts:4](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/selectors/entities.ts#L4)

___

### getAccessToken

▸ **getAccessToken**(): `Generator`<`TakeEffect` \| `SelectEffect` \| `PutEffect`<{ `payload`: [`RefreshTokensRequestPayload`](../wiki/Exports#refreshtokensrequestpayload) ; `type`: ``"@@petrus/REFRESH_TOKENS_REQUEST"``  }\> \| `RaceEffect`<`ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> \| `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\>\>, ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\>, [`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`any`\> & `ApiState` & { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & `Partial`<{ `failure`: `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\> = refreshTokens.failure; `success`: `ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> = refreshTokens.success }\> & { `payload`: { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> ; `type`: ``"@@petrus/ACCESS_TOKEN_AVAILABLE"``  }\>

#### Returns

`Generator`<`TakeEffect` \| `SelectEffect` \| `PutEffect`<{ `payload`: [`RefreshTokensRequestPayload`](../wiki/Exports#refreshtokensrequestpayload) ; `type`: ``"@@petrus/REFRESH_TOKENS_REQUEST"``  }\> \| `RaceEffect`<`ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> \| `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\>\>, ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\>, [`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`any`\> & `ApiState` & { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & `Partial`<{ `failure`: `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\> = refreshTokens.failure; `success`: `ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> = refreshTokens.success }\> & { `payload`: { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> ; `type`: ``"@@petrus/ACCESS_TOKEN_AVAILABLE"``  }\>

#### Defined in

[src/services/sagas/getAccessToken.ts:47](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/sagas/getAccessToken.ts#L47)

___

### getAuthStateChannel

▸ **getAuthStateChannel**(): `Generator`<`ActionChannelEffect`, `ActionChannelEffect`, `ActionChannelEffect`\>

#### Returns

`Generator`<`ActionChannelEffect`, `ActionChannelEffect`, `ActionChannelEffect`\>

#### Defined in

[src/services/sagas/authState/authState.ts:86](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/sagas/authState/authState.ts#L86)

___

### retrieveTokens

▸ **retrieveTokens**(): `Generator`<`PutEffect`<{ `payload`: `undefined` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_REQUEST"``  }\> \| `Generator`<``null`` \| `void` \| `Record`<`string`, `any`\>, `boolean`, `never`\> \| `PutEffect`<{ `payload`: `boolean` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``  }\>, `void`, `boolean`\>

#### Returns

`Generator`<`PutEffect`<{ `payload`: `undefined` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_REQUEST"``  }\> \| `Generator`<``null`` \| `void` \| `Record`<`string`, `any`\>, `boolean`, `never`\> \| `PutEffect`<{ `payload`: `boolean` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``  }\>, `void`, `boolean`\>

#### Defined in

[src/modules/tokens/modules/retrieval/sagas/retrieveTokens.ts:77](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/modules/tokens/modules/retrieval/sagas/retrieveTokens.ts#L77)

___

### useAuthenticated

▸ **useAuthenticated**(): [`FlowType`](../wiki/FlowType)

#### Returns

[`FlowType`](../wiki/FlowType)

#### Defined in

[src/hooks/useAuthenticated.ts:5](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/hooks/useAuthenticated.ts#L5)

___

### withAuthSession

▸ **withAuthSession**<`Fn`\>(`task`): `Generator`<`TakeEffect` \| `CancelEffect` \| `ForkEffect`<`void`\>, `void`, `Task`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Fn` | extends [`DefaultFn`](../wiki/Exports#defaultfn) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `task` | `Fn` |

#### Returns

`Generator`<`TakeEffect` \| `CancelEffect` \| `ForkEffect`<`void`\>, `void`, `Task`\>

#### Defined in

[src/services/sagas/withAuthSession.ts:18](https://github.com/AckeeCZ/petrus/blob/efbdc33/src/services/sagas/withAuthSession.ts#L18)
