# @ackee/petrus - v6.0.0

## Table of contents

### Enumerations

- [AuthSession](../wiki/AuthSession)
- [FlowType](../wiki/FlowType)
- [PetrusErrorType](../wiki/PetrusErrorType)
- [TokensPersistence](../wiki/TokensPersistence)

### Interfaces

- [AuthenticatedProps](../wiki/AuthenticatedProps)
- [PetrusConfig](../wiki/PetrusConfig)
- [PetrusCustomConfig](../wiki/PetrusCustomConfig)
- [PetrusEntitiesState](../wiki/PetrusEntitiesState)
- [Tokens](../wiki/Tokens)

### Type Aliases

- [ApiKey](../wiki/Exports#apikey)
- [PetrusCredentials](../wiki/Exports#petruscredentials)
- [PetrusLogger](../wiki/Exports#petruslogger)
- [PetrusOAuth](../wiki/Exports#petrusoauth)
- [PetrusTokens](../wiki/Exports#petrustokens)
- [PetrusUser](../wiki/Exports#petrususer)

### Other Variables

- [storageDrivers](../wiki/Exports#storagedrivers)

### Redux Action Creator Variables

- [checkAccessTokenExpiration](../wiki/Exports#checkaccesstokenexpiration)
- [logoutRequest](../wiki/Exports#logoutrequest)
- [setTokensPersistence](../wiki/Exports#settokenspersistence)
- [setUserWithTokens](../wiki/Exports#setuserwithtokens)
- [terminate](../wiki/Exports#terminate)

### Redux Action Type Variables

- [ACCESS\_TOKEN\_AVAILABLE](../wiki/Exports#access_token_available)
- [ACCESS\_TOKEN\_UNAVAILABLE](../wiki/Exports#access_token_unavailable)
- [AUTH\_SESSION\_END](../wiki/Exports#auth_session_end)
- [AUTH\_SESSION\_PAUSE](../wiki/Exports#auth_session_pause)
- [AUTH\_SESSION\_RESUME](../wiki/Exports#auth_session_resume)
- [AUTH\_SESSION\_START](../wiki/Exports#auth_session_start)
- [LOGIN\_FAILURE](../wiki/Exports#login_failure)
- [LOGIN\_SUCCESS](../wiki/Exports#login_success)
- [RETRIEVE\_TOKENS\_REQUEST](../wiki/Exports#retrieve_tokens_request)
- [RETRIEVE\_TOKENS\_RESOLVE](../wiki/Exports#retrieve_tokens_resolve)
- [loginReset](../wiki/Exports#loginreset)

### Configure Functions

- [configure](../wiki/Exports#configure)

### React Component Functions

- [Authenticated](../wiki/Exports#authenticated)

### React Hook Functions

- [useAuthenticated](../wiki/Exports#useauthenticated)

### Redux Action Creator Functions

- [loginRequest](../wiki/Exports#loginrequest)

### Redux Saga Functions

- [getAccessToken](../wiki/Exports#getaccesstoken)
- [retrieveTokens](../wiki/Exports#retrievetokens)
- [withAuthSession](../wiki/Exports#withauthsession)

### Redux Selector Functions

- [accessTokenSelector](../wiki/Exports#accesstokenselector)
- [apiSelector](../wiki/Exports#apiselector)
- [entitiesSelector](../wiki/Exports#entitiesselector)
- [tokensPersistenceSelector](../wiki/Exports#tokenspersistenceselector)
- [tokensSelector](../wiki/Exports#tokensselector)

### Utilities Functions

- [createExpirationDate](../wiki/Exports#createexpirationdate)
- [isPetrusError](../wiki/Exports#ispetruserror)

## Type Aliases

### ApiKey

Ƭ **ApiKey**: ``"fetchUser"`` \| ``"login"`` \| ``"logout"`` \| ``"refreshTokens"`` \| ``"retrieveTokens"``

#### Defined in

[src/constants/index.ts:22](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/constants/index.ts#L22)

___

### PetrusCredentials

Ƭ **PetrusCredentials**: `ConfigurePetrusCredentials` extends { `value`: `unknown`  } ? `ConfigurePetrusCredentials`[``"value"``] : `void`

#### Defined in

[src/types/index.ts:32](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L32)

___

### PetrusLogger

Ƭ **PetrusLogger**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `error` | `Console`[``"error"``] |
| `warn` | `Console`[``"warn"``] |

#### Defined in

[src/types/index.ts:63](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L63)

___

### PetrusOAuth

Ƭ **PetrusOAuth**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `searchParams` | `Record`<`string`, `any`\> |

#### Defined in

[src/types/index.ts:59](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L59)

___

### PetrusTokens

Ƭ **PetrusTokens**: `ConfigurePetrusTokens` extends { `value`: [`Tokens`](../wiki/Tokens)  } ? `ConfigurePetrusTokens`[``"value"``] : [`Tokens`](../wiki/Tokens)

#### Defined in

[src/types/index.ts:50](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L50)

___

### PetrusUser

Ƭ **PetrusUser**: `ConfigurePetrusUser` extends { `value`: `unknown`  } ? `ConfigurePetrusUser`[``"value"``] : `any`

#### Defined in

[src/types/index.ts:30](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/types/index.ts#L30)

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

[src/config/index.ts:5](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/config/index.ts#L5)

___

## Redux Action Creator Variables

### checkAccessTokenExpiration

• `Const` **checkAccessTokenExpiration**: `ActionCreatorWithoutPayload`<``"@@petrus/CHECK_ACCESS_TOKEN_EXPIRATION"``\>

This action will trigger a saga that checks if the access token is expired. If it's, then the access token is refreshed.

**`example`**
```ts
import { put } from 'redux-saga/effects';
import { checkAccessTokenExpiration } from '@ackee/petrus';

export function* saga() {
  yield put(checkAccessTokenExpiration());
}
```

#### Defined in

[src/modules/tokens/modules/refreshment/actions/general.ts:22](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/tokens/modules/refreshment/actions/general.ts#L22)

___

### logoutRequest

• `Const` **logoutRequest**: `ActionCreatorWithoutPayload`<``"@@petrus/LOGOUT_REQUEST"``\> = `logout.request`

Triggers a user logout flow: tokens are cleared from a persistent storage and any auth. data are cleared from the reducer.

**`example`**
```ts
  import { put } from 'redux-saga/effects';
  import { logoutRequest } from '@ackee/petrus';

  function* logoutSaga() {
      yield put(logoutRequest());
  }
```

#### Defined in

[src/modules/auth-session/actions/logout.ts:35](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/auth-session/actions/logout.ts#L35)

___

### setTokensPersistence

• `Const` **setTokensPersistence**: `ActionCreatorWithPayload`<[`TokensPersistence`](../wiki/TokensPersistence), ``"@@petrus/SET_TOKENS_PERSISTENCE"``\>

**`example`**
__1. Override the default `tokensPersistence` value:__
```ts
import { configure, TokensPersistence } from '@ackee/petrus';

const { saga, reducer } = configure({
    // ...
    initialState: {
        tokensPersistence: TokensPersistence.NONE,
    },
});
```

**`example`**
__2. Set tokens persistence dynamically:__
```ts
import { put } from 'redux-saga/effects';
import { setTokensPersistence, TokensPersistence } from '@ackee/petrus';

function* disableTokensPersistence() {
    yield put(setTokensPersistence(TokensPersistence.NONE));
}

function* enableTokensPersistence() {
    yield put(setTokensPersistence(TokensPersistence.LOCAL));
}
```

#### Defined in

[src/modules/tokens/modules/storage/actions/index.ts:40](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/tokens/modules/storage/actions/index.ts#L40)

___

### setUserWithTokens

• `Const` **setUserWithTokens**: `ActionCreatorWithPreparedPayload`<[user: any, tokens: Tokens], { `tokens`: [`Tokens`](../wiki/Tokens) ; `user`: `any`  }, ``"@@petrus/SET_USER_WITH_TOKENS"``, `never`, `never`\>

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

[src/modules/auth-session/actions/setUserWithTokens.ts:41](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/auth-session/actions/setUserWithTokens.ts#L41)

___

### terminate

• `Const` **terminate**: `ActionCreatorWithoutPayload`<``"@@petrus/TERMINATE"``\>

Calls cancel redux saga effect on root Petrus saga and therefore end all infinite loops within.
This cancel the saga returned from the `configure` method.

#### Defined in

[src/services/actions/control.ts:14](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/actions/control.ts#L14)

___

## Redux Action Type Variables

### ACCESS\_TOKEN\_AVAILABLE

• `Const` **ACCESS\_TOKEN\_AVAILABLE**: ``"@@petrus/ACCESS_TOKEN_AVAILABLE"``

When the access token becomes available, this action is dispatched (on LOGIN_SUCCESS and REFRESH_TOKENS_SUCCESS).

#### Defined in

[src/services/actions/accessTokenAvailability.ts:28](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/actions/accessTokenAvailability.ts#L28)

___

### ACCESS\_TOKEN\_UNAVAILABLE

• `Const` **ACCESS\_TOKEN\_UNAVAILABLE**: ``"@@petrus/ACCESS_TOKEN_UNAVAILABLE"``

Access token becomes unavailable on logout or when tokens refreshment start.
It's guaranteed that the `ACCESS_TOKEN_UNAVAILABLE` action will be dispatched only once after `ACCESS_TOKEN_AVAILABLE`.

#### Defined in

[src/services/actions/accessTokenAvailability.ts:35](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/actions/accessTokenAvailability.ts#L35)

___

### AUTH\_SESSION\_END

• `Const` **AUTH\_SESSION\_END**: ``"@@petrus/AUTH_SESSION_END"``

The `AUTH_SESSION_END` action is triggered on `AUTH_LOGOUT_SUCCESS` or `REFRESH_TOKENS_FAILURE`.

#### Defined in

[src/services/actions/authSession.ts:69](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/actions/authSession.ts#L69)

___

### AUTH\_SESSION\_PAUSE

• `Const` **AUTH\_SESSION\_PAUSE**: ``"@@petrus/AUTH_SESSION_PAUSE"``

This action is triggered on the access token refreshment start.

#### Defined in

[src/services/actions/authSession.ts:55](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/actions/authSession.ts#L55)

___

### AUTH\_SESSION\_RESUME

• `Const` **AUTH\_SESSION\_RESUME**: ``"@@petrus/AUTH_SESSION_RESUME"``

If access token refreshment was successful, `AUTH_SESSION_RESUME` is triggered. It's guaranteed it will be dispatched only after `AUTH_SESSION_PAUSE` action.

#### Defined in

[src/services/actions/authSession.ts:62](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/actions/authSession.ts#L62)

___

### AUTH\_SESSION\_START

• `Const` **AUTH\_SESSION\_START**: ``"@@petrus/AUTH_SESSION_START"``

Once a user has been successfully logged in, this action is dispatched. It's guaranteed that `AUTH_SESSION_END` must be triggered first before another `AUTH_SESSION_START` trigger.

**`example`**
```ts
import { put } from 'redux-saga/effects';
import { AUTH_SESSION_START } from '@ackee/petrus';

function* watchAuthSession() {
    yield takeEvery(AUTH_SESSION_START, function* (action) {
        // ...
    });
}
```

#### Defined in

[src/services/actions/authSession.ts:48](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/actions/authSession.ts#L48)

___

### LOGIN\_FAILURE

• `Const` **LOGIN\_FAILURE**: ``"@@petrus/LOGIN_FAILURE"``

Triggered on failed login.

#### Defined in

[src/modules/auth-session/actions/login.ts:86](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/auth-session/actions/login.ts#L86)

___

### LOGIN\_SUCCESS

• `Const` **LOGIN\_SUCCESS**: ``"@@petrus/LOGIN_SUCCESS"``

Triggered on successful login.

**`example`**
```ts
function* handleLogin() {
   // dispatch login request to '@ackee/petrus'
   yield put(loginRequest({
       email: 'user@test.com',
       password: 'supersecret',
   }));

   // wait for the request to resolve
   const result = yield take([LOGIN_SUCCESS, LOGIN_FAILURE]);

   // and then do something (e.g. display login error, redirect user to auth. content)
}
```

#### Defined in

[src/modules/auth-session/actions/login.ts:79](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/auth-session/actions/login.ts#L79)

___

### RETRIEVE\_TOKENS\_REQUEST

• `Const` **RETRIEVE\_TOKENS\_REQUEST**: ``"@@petrus/RETRIEVE_TOKENS_REQUEST"``

This action is triggered right before tokens retrieval from a local storage begins.

#### Defined in

[src/modules/tokens/modules/retrieval/actions/index.ts:27](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/tokens/modules/retrieval/actions/index.ts#L27)

___

### RETRIEVE\_TOKENS\_RESOLVE

• `Const` **RETRIEVE\_TOKENS\_RESOLVE**: ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``

This action contains `payload.tokensRetrieved` flag with the tokens retrieval result.

#### Defined in

[src/modules/tokens/modules/retrieval/actions/index.ts:33](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/tokens/modules/retrieval/actions/index.ts#L33)

___

### loginReset

• `Const` **loginReset**: `ActionCreatorWithoutPayload`<``"@@petrus/LOGIN_RESET"``\> = `login.reset`

#### Defined in

[src/modules/auth-session/actions/login.ts:56](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/auth-session/actions/login.ts#L56)

## Configure Functions

### configure

▸ **configure**(`customConfig`): `Object`

**`example`**
```ts
  interface Credentials {
      email: string;
      password: string;
  }
  interface UserInfo {
      id: string;
      name: string;
  }

  type RootState = ReturnType<typeof rootReducer>;

  declare module '@ackee/petrus' {
          interface ConfigurePetrusCredentials {
              value: Credentials;
          }

          interface ConfigurePetrusUser {
              value: UserInfo;
          }

          interface ConfigurePetrusAppRootState {
              value: BackgroundRootState;
          }
  }

  export const { reducer, saga } = configure({
      selector: state => state.auth,
      handlers: {
          authenticate(credentials: PetrusCredentials) {
              const user: PetrusUser | undefined = {
                  id: '1',
                  name: 'Bob',
              };

              const tokens: PetrusTokens = {
                  accessToken: {
                      token: '...',
                      expiration: '...',
                  },
                  refreshToken: {
                      token: '...',
                  },
              };

              return {
                  user,
                  tokens,
              };
          },
          refreshTokens(tokens: Required<PetrusTokens>) {
              const freshTokens: PetrusTokens = {
                  accessToken: {
                      token: '...',
                      expiration: '...',
                  },
                  refreshToken: {
                      token: '...',
                  },
              };

              return freshTokens;
          },
          getAuthUser(tokens: PetrusTokens) {
              const user: PetrusUser = {
                  id: '1',
                  name: 'Bob',
              };

              return user;
          },
      },
  });
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `customConfig` | [`PetrusCustomConfig`](../wiki/PetrusCustomConfig) |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `reducer` | `Reducer`<`CombinedState`<`Object`\>, `AnyAction`\> |
| `saga` | () => `Generator`<`TakeEffect` \| `CancelEffect` \| `ForkEffect`<`Generator`<`AllEffect`<`Generator`<`AllEffect`<``false`` \| `Generator`<`any`, `void`, `unknown`\>\>, `void`, `unknown`\>\>, `void`, `unknown`\>\>, `void`, `Task`\> |

#### Defined in

[src/configure/index.ts:89](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/configure/index.ts#L89)

___

## React Component Functions

### Authenticated

▸ **Authenticated**(`__namedParameters`): ``null`` \| `Element`

  -   `children` rendered if `flowType === FlowType.AUTHENTICATED`: valid access token and auth user are available.
  -   `FallbackComponent` rendered if `flowType === FlowType.ANONYMOUS`: app is unauthorized
  -   `Loader` renderer whenever the app can't determinate if the `flowType` is `FlowType.AUTHENTICATED` ir `FlowType.ANONYMOUS`: authorized or not.

**`example`**
```tsx
import React from 'react';
import { Authenticated } from '@ackee/petrus';
import MyLoginForm from './MyLoginForm';

const MyLoader = () => <div>Loading...</div>;

const MyComponent = () => (
    <Authenticated FallbackComponent={MyLoginForm} LoaderComponent={MyLoader}>
        <div>Private content</div>
    </Authenticated>
);
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `__namedParameters` | [`AuthenticatedProps`](../wiki/AuthenticatedProps) |

#### Returns

``null`` \| `Element`

#### Defined in

[src/components/Authenticated/Authenticated.tsx:35](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/components/Authenticated/Authenticated.tsx#L35)

___

## React Hook Functions

### useAuthenticated

▸ **useAuthenticated**(): [`FlowType`](../wiki/FlowType)

#### Returns

[`FlowType`](../wiki/FlowType)

#### Defined in

[src/hooks/useAuthenticated.ts:8](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/hooks/useAuthenticated.ts#L8)

___

## Redux Action Creator Functions

### loginRequest

▸ **loginRequest**(`payload`): `Object`

The credentials object is passed to the `authenticate` handler you've provided in the `configure` method.

**`example`**
```ts
import { loginRequest } from '@ackee/petrus';

function* login() {
   yield put(loginRequest({
       email: 'user@test.com',
       password: 'password123'
   }))
}

// ...
// in `authenticate` handler:
configure({
    // ...
   handlers: {
   // ...
     authenticate: function* authenticateHandler({ email, password }) {
         // Use the credentials to sign-in user
     }
   }
})
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `payload` | `void` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `payload` | `undefined` |
| `type` | ``"@@petrus/LOGIN_REQUEST"`` |

#### Defined in

[src/modules/auth-session/actions/login.ts:51](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/auth-session/actions/login.ts#L51)

___

## Redux Saga Functions

### getAccessToken

▸ **getAccessToken**(): `Generator`<`any`, ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  }, `unknown`\>

Generator function returning PetrusTokens['accessToken'] or `null`.

**`example`**
```ts
import { getAccessToken } from '@ackee/petrus';

function* mySaga() {
    const accessToken = yield* getAccessToken();

    console.log(accessToken);
}
```

#### Returns

`Generator`<`any`, ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  }, `unknown`\>

#### Defined in

[src/services/sagas/getAccessToken.ts:88](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/sagas/getAccessToken.ts#L88)

___

### retrieveTokens

▸ **retrieveTokens**(): `Generator`<`any`, `void`, `unknown`\>

#### Returns

`Generator`<`any`, `void`, `unknown`\>

#### Defined in

[src/modules/tokens/modules/retrieval/sagas/retrieveTokens.ts:88](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/tokens/modules/retrieval/sagas/retrieveTokens.ts#L88)

___

### withAuthSession

▸ **withAuthSession**<`Fn`\>(`task`): `Generator`<`any`, `void`, `unknown`\>

A generator function that receives any function as 1st parameter. The provided function will be launched on `AUTH_SESSION_START` action and cancelled on `AUTH_SESSION_END`.
Note that `withAuthSession` is a blocking task (if you need to make it non-blocking one, use it with `fork` effect).

**`example`**
```ts
import { withAuthSession } from '@ackee/petrus';

function* myAuthSaga() {}

export default function* () {
    yield* withAuthSession(myAuthSaga);
    // non-blocking version: yield fork(withAuthSession, myAuthSaga);
}
```

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Fn` | extends `DefaultFn` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `task` | `Fn` |

#### Returns

`Generator`<`any`, `void`, `unknown`\>

#### Defined in

[src/services/sagas/withAuthSession.ts:40](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/sagas/withAuthSession.ts#L40)

___

## Redux Selector Functions

### accessTokenSelector

▸ **accessTokenSelector**(`state`): ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  }

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `any` |

#### Returns

``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  }

#### Defined in

[src/services/selectors/tokens.ts:17](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/selectors/tokens.ts#L17)

___

### apiSelector

▸ **apiSelector**(`state`, `apiKey`): `ApiState`

**`example`**
```ts
import { select } from 'redux-saga/effects';
import { createSelector } from 'reselect';
import { apiSelector } from '@ackee/petrus';

const fetchUserSelector = createSelector(apiSelector, api => api.fetchUser);

function* selectFetchUser() {
    const { inProgress, success, error } = yield select(fetchUserSelector);
    // ...
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `any` |
| `apiKey` | [`ApiKey`](../wiki/Exports#apikey) |

#### Returns

`ApiState`

#### Defined in

[src/services/selectors/api.ts:22](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/selectors/api.ts#L22)

___

### entitiesSelector

▸ **entitiesSelector**(`state`): [`PetrusEntitiesState`](../wiki/PetrusEntitiesState)

**`example`**
```ts
import { select } from 'redux-saga/effects';
import { createSelector } from 'reselect';
import { entitiesSelector } from '@ackee/petrus';

const authUserSelector = createSelector(entitiesSelector, entities => entities.user);

function* selectAuthUser() {
    const authUser = yield select(authUserSelector);
    // ...
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `any` |

#### Returns

[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)

#### Defined in

[src/services/selectors/entities.ts:21](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/selectors/entities.ts#L21)

___

### tokensPersistenceSelector

▸ **tokensPersistenceSelector**(`state`): [`TokensPersistence`](../wiki/TokensPersistence)

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `any` |

#### Returns

[`TokensPersistence`](../wiki/TokensPersistence)

#### Defined in

[src/services/selectors/tokens.ts:12](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/selectors/tokens.ts#L12)

___

### tokensSelector

▸ **tokensSelector**(`state`): ``null`` \| [`Tokens`](../wiki/Tokens)

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | `any` |

#### Returns

``null`` \| [`Tokens`](../wiki/Tokens)

#### Defined in

[src/services/selectors/tokens.ts:7](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/services/selectors/tokens.ts#L7)

___

## Utilities Functions

### createExpirationDate

▸ **createExpirationDate**(`expiresIn`): ``null`` \| `string`

Converts duration in ms to timestamp.

**`example`**
```ts
import { createExpirationDate } from '@ackee/petrus';

// expiratioDate will be in following format: "2019-02-19T21:02:57.970Z"
const expirationDate = createExpirationDate(3600 * 1000);

// VALID:
createExpirationDate('3600000');
createExpirationDate(null);
createExpirationDate(undefined);

// INVALID:
createExpirationDate('foo');
createExpirationDate('foo123');
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `expiresIn` | `undefined` \| ``null`` \| `string` \| `number` | **value** in **ms** when access token expires |

#### Returns

``null`` \| `string`

Access token expiration **date** in ISO string format.

#### Defined in

[src/modules/oAuth/utils/createExpirationDate.ts:26](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/modules/oAuth/utils/createExpirationDate.ts#L26)

___

### isPetrusError

▸ **isPetrusError**(`error`): error is PetrusError<Error\>

TS type guard function for PetrusError.

#### Parameters

| Name | Type |
| :------ | :------ |
| `error` | `unknown` |

#### Returns

error is PetrusError<Error\>

#### Defined in

[src/config/index.ts:59](https://github.com/AckeeCZ/petrus/blob/d5cf6a4/src/config/index.ts#L59)
