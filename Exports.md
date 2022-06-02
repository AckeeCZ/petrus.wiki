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

- [PetrusCredentials](../wiki/Exports#petruscredentials)
- [PetrusLogger](../wiki/Exports#petruslogger)
- [PetrusOAuth](../wiki/Exports#petrusoauth)
- [PetrusTokens](../wiki/Exports#petrustokens)
- [PetrusUser](../wiki/Exports#petrususer)
- [StorageDriver](../wiki/Exports#storagedriver)

### Other Variables

- [storageDrivers](../wiki/Exports#storagedrivers)

### Redux Action Variables

- [accessTokenAvailable](../wiki/Exports#accesstokenavailable)
- [accessTokenUnavailable](../wiki/Exports#accesstokenunavailable)
- [authSessionEnd](../wiki/Exports#authsessionend)
- [authSessionPause](../wiki/Exports#authsessionpause)
- [authSessionResume](../wiki/Exports#authsessionresume)
- [authSessionStart](../wiki/Exports#authsessionstart)
- [checkAccessTokenExpiration](../wiki/Exports#checkaccesstokenexpiration)
- [login](../wiki/Exports#login)
- [logout](../wiki/Exports#logout)
- [retrieveTokensRequest](../wiki/Exports#retrievetokensrequest)
- [retrieveTokensResolve](../wiki/Exports#retrievetokensresolve)
- [setTokensPersistence](../wiki/Exports#settokenspersistence)
- [setUserWithTokens](../wiki/Exports#setuserwithtokens)
- [terminate](../wiki/Exports#terminate)

### Redux Selector Variables

- [accessTokenSelector](../wiki/Exports#accesstokenselector)
- [tokensPersistenceSelector](../wiki/Exports#tokenspersistenceselector)
- [tokensSelector](../wiki/Exports#tokensselector)

### HOC Functions

- [authorizable](../wiki/Exports#authorizable)

### Other Functions

- [configure](../wiki/Exports#configure)

### React Component Functions

- [Authenticated](../wiki/Exports#authenticated)

### React Hook Functions

- [useAuthenticated](../wiki/Exports#useauthenticated)

### Redux Saga Functions

- [getAccessToken](../wiki/Exports#getaccesstoken)
- [retrieveTokens](../wiki/Exports#retrievetokens)
- [withAuthSession](../wiki/Exports#withauthsession)

### Redux Selector Functions

- [apiSelector](../wiki/Exports#apiselector)
- [entitiesSelector](../wiki/Exports#entitiesselector)

### Utilities Functions

- [createExpirationDate](../wiki/Exports#createexpirationdate)

## Type Aliases

### PetrusCredentials

Ƭ **PetrusCredentials**: `any`

#### Defined in

[src/types/index.ts:16](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/types/index.ts#L16)

___

### PetrusLogger

Ƭ **PetrusLogger**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `error` | `Console`[``"error"``] |

#### Defined in

[src/types/index.ts:10](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/types/index.ts#L10)

___

### PetrusOAuth

Ƭ **PetrusOAuth**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `searchParams` | `Record`<`string`, `any`\> |

#### Defined in

[src/types/index.ts:32](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/types/index.ts#L32)

___

### PetrusTokens

Ƭ **PetrusTokens**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `accessToken` | { `expiration?`: `string` \| ``null`` ; `token`: `string`  } & `Record`<`string`, `any`\> |
| `refreshToken?` | { `token`: `string`  } & `Record`<`string`, `any`\> |

#### Defined in

[src/types/index.ts:18](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/types/index.ts#L18)

___

### PetrusUser

Ƭ **PetrusUser**: `any`

#### Defined in

[src/types/index.ts:14](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/types/index.ts#L14)

___

### StorageDriver

Ƭ **StorageDriver**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `get` | <Key, Value\>(`k`: `Key`) => `HandlerReturnValue`<`void` \| `Value`\> |
| `remove` | <Key\>(`k`: `Key`) => `HandlerReturnValue`<`void`\> |
| `set` | <Key, Value\>(`k`: `Key`, `v`: `Value`) => `HandlerReturnValue`<`void`\> |

#### Defined in

[src/config/types.ts:3](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/config/types.ts#L3)

## Other Variables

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

[src/config/index.ts:5](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/config/index.ts#L5)

___

## Redux Action Variables

### accessTokenAvailable

• `Const` **accessTokenAvailable**: `ActionCreatorWithPayload`<{ `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\>, ``"@@petrus/ACCESS_TOKEN_AVAILABLE"``\>

#### Defined in

[src/services/actions/accessTokenAvailability.ts:13](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/actions/accessTokenAvailability.ts#L13)

___

### accessTokenUnavailable

• `Const` **accessTokenUnavailable**: `ActionCreatorWithoutPayload`<``"@@petrus/ACCESS_TOKEN_UNAVAILABLE"``\>

#### Defined in

[src/services/actions/accessTokenAvailability.ts:20](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/actions/accessTokenAvailability.ts#L20)

___

### authSessionEnd

• `Const` **authSessionEnd**: `ActionCreatorWithoutPayload`<``"@@petrus/AUTH_SESSION_END"``\>

#### Defined in

[src/services/actions/authSession.ts:19](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/actions/authSession.ts#L19)

___

### authSessionPause

• `Const` **authSessionPause**: `ActionCreatorWithoutPayload`<``"@@petrus/AUTH_SESSION_PAUSE"``\>

#### Defined in

[src/services/actions/authSession.ts:24](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/actions/authSession.ts#L24)

___

### authSessionResume

• `Const` **authSessionResume**: `ActionCreatorWithoutPayload`<``"@@petrus/AUTH_SESSION_RESUME"``\>

#### Defined in

[src/services/actions/authSession.ts:29](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/actions/authSession.ts#L29)

___

### authSessionStart

• `Const` **authSessionStart**: `ActionCreatorWithoutPayload`<``"@@petrus/AUTH_SESSION_START"``\>

#### Defined in

[src/services/actions/authSession.ts:14](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/actions/authSession.ts#L14)

___

### checkAccessTokenExpiration

• `Const` **checkAccessTokenExpiration**: `ActionCreatorWithoutPayload`<``"@@petrus/CHECK_ACCESS_TOKEN_EXPIRATION"``\>

#### Defined in

[src/modules/tokens/modules/refreshment/actions/general.ts:11](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/modules/tokens/modules/refreshment/actions/general.ts#L11)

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

[src/modules/auth-session/actions/login.ts:16](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/modules/auth-session/actions/login.ts#L16)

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

[src/modules/auth-session/actions/logout.ts:15](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/modules/auth-session/actions/logout.ts#L15)

___

### retrieveTokensRequest

• `Const` **retrieveTokensRequest**: `ActionCreatorWithoutPayload`<``"@@petrus/RETRIEVE_TOKENS_REQUEST"``\>

#### Defined in

[src/modules/tokens/modules/retrieval/actions/index.ts:12](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/modules/tokens/modules/retrieval/actions/index.ts#L12)

___

### retrieveTokensResolve

• `Const` **retrieveTokensResolve**: `ActionCreatorWithPayload`<`boolean`, ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``\>

#### Defined in

[src/modules/tokens/modules/retrieval/actions/index.ts:19](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/modules/tokens/modules/retrieval/actions/index.ts#L19)

___

### setTokensPersistence

• `Const` **setTokensPersistence**: `ActionCreatorWithPayload`<[`TokensPersistence`](../wiki/TokensPersistence), ``"@@petrus/SET_TOKENS_PERSISTENCE"``\>

#### Defined in

[src/modules/tokens/modules/storage/actions/index.ts:12](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/modules/tokens/modules/storage/actions/index.ts#L12)

___

### setUserWithTokens

• `Const` **setUserWithTokens**: `ActionCreatorWithPreparedPayload`<[user: any, tokens: PetrusTokens], { `tokens`: [`PetrusTokens`](../wiki/Exports#petrustokens) ; `user`: `any`  }, ``"@@petrus/SET_USER_WITH_TOKENS"``, `never`, `never`\>

If there is available an auth. user and tokens (e.g. from a user sign up),
this action will store these data as they would come from the `authenticate` handler.
Thus, the user is signed in without an additional API request required.

Note:
If you dispatch this action when a user is already logged in, the logoutRequest action will be first dispatched and then the flow will continue as usual.

**`example`**
 ```ts
  import { put } from 'redux-saga/effects';
  import { setUserWithTokens } from '@ackee/petrus';

  function* signUp({ email, password }) {
      const { data } = yield api.post('/auth/sign-up', {
          email,
          password,
      });
      const { user, accessToken, refreshToken, expiration } = data;

      yield put(
          setUserWithTokens(user, {
              accessToken: {
                  token: accessToken,
                  expiration,
              },
              refreshToken: {
                  token: refreshToken,
              },
          }),
      );
  }
  ```

#### Defined in

[src/modules/auth-session/actions/setUserWithTokens.ts:41](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/modules/auth-session/actions/setUserWithTokens.ts#L41)

___

### terminate

• `Const` **terminate**: `ActionCreatorWithoutPayload`<``"@@petrus/TERMINATE"``\>

#### Defined in

[src/services/actions/control.ts:11](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/actions/control.ts#L11)

___

## Redux Selector Variables

### accessTokenSelector

• `Const` **accessTokenSelector**: (`state`: `never`, ...`params`: []) => ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & `OutputSelectorFields`<(...`args`: [``null`` \| [`PetrusTokens`](../wiki/Exports#petrustokens)]) => { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & { `clearCache`: () => `void`  }\> & { `clearCache`: () => `void`  }

#### Defined in

[src/services/selectors/tokens.ts:17](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/selectors/tokens.ts#L17)

___

### tokensPersistenceSelector

• `Const` **tokensPersistenceSelector**: (`state`: {}, ...`params`: []) => [`TokensPersistence`](../wiki/TokensPersistence) & `OutputSelectorFields`<(...`args`: [[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`unknown`\>]) => [`NONE`](../wiki/TokensPersistence#none) & { `clearCache`: () => `void`  } & [`LOCAL`](../wiki/TokensPersistence#local) & { `clearCache`: () => `void`  } & [`SESSION`](../wiki/TokensPersistence#session) & { `clearCache`: () => `void`  }\> & { `clearCache`: () => `void`  }

#### Defined in

[src/services/selectors/tokens.ts:12](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/selectors/tokens.ts#L12)

___

### tokensSelector

• `Const` **tokensSelector**: (`state`: {}, ...`params`: []) => ``null`` \| [`PetrusTokens`](../wiki/Exports#petrustokens) & `OutputSelectorFields`<(...`args`: [[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`unknown`\>]) => [`PetrusTokens`](../wiki/Exports#petrustokens) & { `clearCache`: () => `void`  }\> & { `clearCache`: () => `void`  }

#### Defined in

[src/services/selectors/tokens.ts:7](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/selectors/tokens.ts#L7)

## HOC Functions

### authorizable

▸ **authorizable**(`AuthorizableComponent`, `Firewall`, `Loader?`): (`props`: `any`) => `Element`

High order component that based on current state of the `auth` reducer renders one of these components:

  -   `AuthorizableComponent` it is rendered only if an authorized user had been fetched (-> `state.auth.user`)
  -   `Firewall` is rendered if application isn't authorized
  -   `Loader` (optional) is renderer whenever the app can't determinate if it's authorized or not (e.g. when app is loading and it doesn't know yet if tokens are available or not)

**`deprecated`** Use `Authenticated` component instead.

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

[src/HOC/authorizable.jsx:18](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/HOC/authorizable.jsx#L18)

___

## Other Functions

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

[src/configure/index.ts:11](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/configure/index.ts#L11)

___

## React Component Functions

### Authenticated

▸ **Authenticated**(`__namedParameters`): ``null`` \| `Element`

  -   `children` rendered if `flowType === FlowType.AUTHENTICATED`: valid access token and auth user are available.
  -   `FallbackComponent` rendered if `flowType === FlowType.ANONYMOUS`: app is unauthorized
  -   `Loader` renderer whenever the app can't determinate if the `flowType` is `FlowType.AUTHENTICATED` ir `FlowType.ANONYMOUS`: authorized or not.

#### Parameters

| Name | Type |
| :------ | :------ |
| `__namedParameters` | [`AuthenticatedProps`](../wiki/AuthenticatedProps) |

#### Returns

``null`` \| `Element`

#### Defined in

[src/components/Authenticated/Authenticated.tsx:19](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/components/Authenticated/Authenticated.tsx#L19)

___

## React Hook Functions

### useAuthenticated

▸ **useAuthenticated**(): [`FlowType`](../wiki/FlowType)

#### Returns

[`FlowType`](../wiki/FlowType)

#### Defined in

[src/hooks/useAuthenticated.ts:8](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/hooks/useAuthenticated.ts#L8)

___

## Redux Saga Functions

### getAccessToken

▸ **getAccessToken**(): `Generator`<`TakeEffect` \| `SelectEffect` \| `PutEffect`<{ `payload`: `RefreshTokensRequestPayload` ; `type`: ``"@@petrus/REFRESH_TOKENS_REQUEST"``  }\> \| `RaceEffect`<`ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> \| `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\>\>, ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\>, [`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`any`\> & `ApiState` & { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & `Partial`<{ `failure`: `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\> = refreshTokens.failure; `success`: `ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> = refreshTokens.success }\> & { `payload`: { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> ; `type`: ``"@@petrus/ACCESS_TOKEN_AVAILABLE"``  }\>

#### Returns

`Generator`<`TakeEffect` \| `SelectEffect` \| `PutEffect`<{ `payload`: `RefreshTokensRequestPayload` ; `type`: ``"@@petrus/REFRESH_TOKENS_REQUEST"``  }\> \| `RaceEffect`<`ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> \| `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\>\>, ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\>, [`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`any`\> & `ApiState` & { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & `Partial`<{ `failure`: `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\> = refreshTokens.failure; `success`: `ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> = refreshTokens.success }\> & { `payload`: { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> ; `type`: ``"@@petrus/ACCESS_TOKEN_AVAILABLE"``  }\>

#### Defined in

[src/services/sagas/getAccessToken.ts:50](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/sagas/getAccessToken.ts#L50)

___

### retrieveTokens

▸ **retrieveTokens**(): `Generator`<`PutEffect`<{ `payload`: `undefined` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_REQUEST"``  }\> \| `Generator`<``null`` \| `void` \| `Record`<`string`, `any`\>, `boolean`, `never`\> \| `PutEffect`<{ `payload`: `boolean` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``  }\>, `void`, `boolean`\>

#### Returns

`Generator`<`PutEffect`<{ `payload`: `undefined` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_REQUEST"``  }\> \| `Generator`<``null`` \| `void` \| `Record`<`string`, `any`\>, `boolean`, `never`\> \| `PutEffect`<{ `payload`: `boolean` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``  }\>, `void`, `boolean`\>

#### Defined in

[src/modules/tokens/modules/retrieval/sagas/retrieveTokens.ts:80](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/modules/tokens/modules/retrieval/sagas/retrieveTokens.ts#L80)

___

### withAuthSession

▸ **withAuthSession**<`Fn`\>(`task`): `Generator`<`TakeEffect` \| `CancelEffect` \| `ForkEffect`<`void`\>, `void`, `Task`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Fn` | extends `DefaultFn` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `task` | `Fn` |

#### Returns

`Generator`<`TakeEffect` \| `CancelEffect` \| `ForkEffect`<`void`\>, `void`, `Task`\>

#### Defined in

[src/services/sagas/withAuthSession.ts:21](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/sagas/withAuthSession.ts#L21)

___

## Redux Selector Functions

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

[src/services/selectors/api.ts:7](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/selectors/api.ts#L7)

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

[src/services/selectors/entities.ts:7](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/services/selectors/entities.ts#L7)

___

## Utilities Functions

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

[src/modules/oAuth/utils/createExpirationDate.ts:7](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/modules/oAuth/utils/createExpirationDate.ts#L7)
