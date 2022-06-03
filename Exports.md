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

### Redux Action Creator Variables

- [checkAccessTokenExpiration](../wiki/Exports#checkaccesstokenexpiration)
- [loginRequest](../wiki/Exports#loginrequest)
- [logoutRequest](../wiki/Exports#logoutrequest)
- [setUserWithTokens](../wiki/Exports#setuserwithtokens)
- [terminate](../wiki/Exports#terminate)

### Redux Action Creator

### Override the default &#x60;tokensPersistence&#x60; value Variables

- [setTokensPersistence](../wiki/Exports#settokenspersistence)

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

[src/types/index.ts:16](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L16)

___

### PetrusLogger

Ƭ **PetrusLogger**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `error` | `Console`[``"error"``] |

#### Defined in

[src/types/index.ts:10](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L10)

___

### PetrusOAuth

Ƭ **PetrusOAuth**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `searchParams` | `Record`<`string`, `any`\> |

#### Defined in

[src/types/index.ts:32](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L32)

___

### PetrusTokens

Ƭ **PetrusTokens**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `accessToken` | { `expiration?`: `string` \| ``null`` ; `token`: `string`  } & `Record`<`string`, `any`\> |
| `refreshToken?` | { `token`: `string`  } & `Record`<`string`, `any`\> |

#### Defined in

[src/types/index.ts:18](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L18)

___

### PetrusUser

Ƭ **PetrusUser**: `any`

#### Defined in

[src/types/index.ts:14](https://github.com/AckeeCZ/petrus/blob/45471db/src/types/index.ts#L14)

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

[src/config/types.ts:3](https://github.com/AckeeCZ/petrus/blob/45471db/src/config/types.ts#L3)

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

[src/config/index.ts:5](https://github.com/AckeeCZ/petrus/blob/45471db/src/config/index.ts#L5)

___

## Redux Action Creator Variables

### checkAccessTokenExpiration

• `Const` **checkAccessTokenExpiration**: `ActionCreatorWithoutPayload`<``"@@petrus/CHECK_ACCESS_TOKEN_EXPIRATION"``\>

This action will trigger a saga that checks if the access token is expired. If it's, then the access token is refreshed.

#### Defined in

[src/modules/tokens/modules/refreshment/actions/general.ts:12](https://github.com/AckeeCZ/petrus/blob/45471db/src/modules/tokens/modules/refreshment/actions/general.ts#L12)

___

### loginRequest

• `Const` **loginRequest**: `ActionCreatorWithPayload`<`any`, ``"@@petrus/LOGIN_REQUEST"``\> = `login.request`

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

#### Defined in

[src/modules/auth-session/actions/login.ts:50](https://github.com/AckeeCZ/petrus/blob/45471db/src/modules/auth-session/actions/login.ts#L50)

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

[src/modules/auth-session/actions/logout.ts:35](https://github.com/AckeeCZ/petrus/blob/45471db/src/modules/auth-session/actions/logout.ts#L35)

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

[src/modules/auth-session/actions/setUserWithTokens.ts:41](https://github.com/AckeeCZ/petrus/blob/45471db/src/modules/auth-session/actions/setUserWithTokens.ts#L41)

___

### terminate

• `Const` **terminate**: `ActionCreatorWithoutPayload`<``"@@petrus/TERMINATE"``\>

Calls cancel redux saga effect on root Petrus saga and therefore end all infinite loops within.
This cancel the saga returned from the `configure` method.

#### Defined in

[src/services/actions/control.ts:14](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/actions/control.ts#L14)

___

## Redux Action Creator

### Override the default &#x60;tokensPersistence&#x60; value Variables

### setTokensPersistence

• `Const` **setTokensPersistence**: `ActionCreatorWithPayload`<[`TokensPersistence`](../wiki/TokensPersistence), ``"@@petrus/SET_TOKENS_PERSISTENCE"``\>

**`example`**
```ts
import { configure, TokensPersistence } from '@ackee/petrus';

const { saga, reducer } = configure({
    // ...
    initialState: {
        tokensPersistence: TokensPersistence.NONE,
    },
});
```

### Set tokens persistence dynamically

**`example`**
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

[src/modules/tokens/modules/storage/actions/index.ts:40](https://github.com/AckeeCZ/petrus/blob/45471db/src/modules/tokens/modules/storage/actions/index.ts#L40)

___

## Redux Action Type Variables

### ACCESS\_TOKEN\_AVAILABLE

• `Const` **ACCESS\_TOKEN\_AVAILABLE**: ``"@@petrus/ACCESS_TOKEN_AVAILABLE"``

When the access token becomes available, this action is dispatched (on LOGIN_SUCCESS and REFRESH_TOKENS_SUCCESS).

#### Defined in

[src/services/actions/accessTokenAvailability.ts:28](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/actions/accessTokenAvailability.ts#L28)

___

### ACCESS\_TOKEN\_UNAVAILABLE

• `Const` **ACCESS\_TOKEN\_UNAVAILABLE**: ``"@@petrus/ACCESS_TOKEN_UNAVAILABLE"``

Access token becomes unavailable on logout or when tokens refreshment start.
It's guaranteed that the `ACCESS_TOKEN_UNAVAILABLE` action will be dispatched only once after `ACCESS_TOKEN_AVAILABLE`.

#### Defined in

[src/services/actions/accessTokenAvailability.ts:35](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/actions/accessTokenAvailability.ts#L35)

___

### AUTH\_SESSION\_END

• `Const` **AUTH\_SESSION\_END**: ``"@@petrus/AUTH_SESSION_END"``

The `AUTH_SESSION_END` action is triggered on `AUTH_LOGOUT_SUCCESS` or `REFRESH_TOKENS_FAILURE`.

#### Defined in

[src/services/actions/authSession.ts:69](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/actions/authSession.ts#L69)

___

### AUTH\_SESSION\_PAUSE

• `Const` **AUTH\_SESSION\_PAUSE**: ``"@@petrus/AUTH_SESSION_PAUSE"``

This action is triggered on the access token refreshment start.

#### Defined in

[src/services/actions/authSession.ts:55](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/actions/authSession.ts#L55)

___

### AUTH\_SESSION\_RESUME

• `Const` **AUTH\_SESSION\_RESUME**: ``"@@petrus/AUTH_SESSION_RESUME"``

If access token refreshment was successful, `AUTH_SESSION_RESUME` is triggered. It's guaranteed it will be dispatched only after `AUTH_SESSION_PAUSE` action.

#### Defined in

[src/services/actions/authSession.ts:62](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/actions/authSession.ts#L62)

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

[src/services/actions/authSession.ts:48](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/actions/authSession.ts#L48)

___

### LOGIN\_FAILURE

• `Const` **LOGIN\_FAILURE**: ``"@@petrus/LOGIN_FAILURE"``

Triggered on failed login.

#### Defined in

[src/modules/auth-session/actions/login.ts:80](https://github.com/AckeeCZ/petrus/blob/45471db/src/modules/auth-session/actions/login.ts#L80)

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

[src/modules/auth-session/actions/login.ts:73](https://github.com/AckeeCZ/petrus/blob/45471db/src/modules/auth-session/actions/login.ts#L73)

___

### RETRIEVE\_TOKENS\_REQUEST

• `Const` **RETRIEVE\_TOKENS\_REQUEST**: ``"@@petrus/RETRIEVE_TOKENS_REQUEST"``

This action is triggered right before tokens retrieval from a local storage begins.

#### Defined in

[src/modules/tokens/modules/retrieval/actions/index.ts:27](https://github.com/AckeeCZ/petrus/blob/45471db/src/modules/tokens/modules/retrieval/actions/index.ts#L27)

___

### RETRIEVE\_TOKENS\_RESOLVE

• `Const` **RETRIEVE\_TOKENS\_RESOLVE**: ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``

This action contains `payload.tokensRetrieved` flag with the tokens retrieval result.

#### Defined in

[src/modules/tokens/modules/retrieval/actions/index.ts:33](https://github.com/AckeeCZ/petrus/blob/45471db/src/modules/tokens/modules/retrieval/actions/index.ts#L33)

___

## Redux Selector Variables

### accessTokenSelector

• `Const` **accessTokenSelector**: (`state`: `never`, ...`params`: []) => ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & `OutputSelectorFields`<(...`args`: [``null`` \| [`PetrusTokens`](../wiki/Exports#petrustokens)]) => { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & { `clearCache`: () => `void`  }\> & { `clearCache`: () => `void`  }

#### Defined in

[src/services/selectors/tokens.ts:17](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/selectors/tokens.ts#L17)

___

### tokensPersistenceSelector

• `Const` **tokensPersistenceSelector**: (`state`: {}, ...`params`: []) => [`TokensPersistence`](../wiki/TokensPersistence) & `OutputSelectorFields`<(...`args`: [[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`unknown`\>]) => [`NONE`](../wiki/TokensPersistence#none) & { `clearCache`: () => `void`  } & [`LOCAL`](../wiki/TokensPersistence#local) & { `clearCache`: () => `void`  } & [`SESSION`](../wiki/TokensPersistence#session) & { `clearCache`: () => `void`  }\> & { `clearCache`: () => `void`  }

#### Defined in

[src/services/selectors/tokens.ts:12](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/selectors/tokens.ts#L12)

___

### tokensSelector

• `Const` **tokensSelector**: (`state`: {}, ...`params`: []) => ``null`` \| [`PetrusTokens`](../wiki/Exports#petrustokens) & `OutputSelectorFields`<(...`args`: [[`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`unknown`\>]) => [`PetrusTokens`](../wiki/Exports#petrustokens) & { `clearCache`: () => `void`  }\> & { `clearCache`: () => `void`  }

#### Defined in

[src/services/selectors/tokens.ts:7](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/selectors/tokens.ts#L7)

## HOC Functions

### authorizable

▸ **authorizable**(`AuthorizableComponent`, `Firewall`, `Loader?`): (`props`: `any`) => `Element`

High order component that based on current state of the `auth` reducer renders one of these components:

  -   `AuthorizableComponent` it is rendered only if an authorized user had been fetched (-> `state.auth.user`)
  -   `Firewall` is rendered if application isn't authorized
  -   `Loader` (optional) is renderer whenever the app can't determinate if it's authorized or not (e.g. when app is loading and it doesn't know yet if tokens are available or not)

**`deprecated`** Use `Authenticated` component instead.

**`example`**
```js
import React from 'react';
import { authorizable } from '@ackee/petrus';

const AuthContent = <div>User is logged in</div>;
const Firewall = <div>Please login</div>;
const Loader = <div>Loading...</div>;

const AuthorizedComponent = authorizable(AuthContent, Firewall, Loader);

export default AuthorizedComponent;
```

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

[src/HOC/authorizable.jsx:32](https://github.com/AckeeCZ/petrus/blob/45471db/src/HOC/authorizable.jsx#L32)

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

[src/configure/index.ts:11](https://github.com/AckeeCZ/petrus/blob/45471db/src/configure/index.ts#L11)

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

[src/components/Authenticated/Authenticated.tsx:35](https://github.com/AckeeCZ/petrus/blob/45471db/src/components/Authenticated/Authenticated.tsx#L35)

___

## React Hook Functions

### useAuthenticated

▸ **useAuthenticated**(): [`FlowType`](../wiki/FlowType)

#### Returns

[`FlowType`](../wiki/FlowType)

#### Defined in

[src/hooks/useAuthenticated.ts:8](https://github.com/AckeeCZ/petrus/blob/45471db/src/hooks/useAuthenticated.ts#L8)

___

## Redux Saga Functions

### getAccessToken

▸ **getAccessToken**(): `Generator`<`TakeEffect` \| `SelectEffect` \| `PutEffect`<{ `payload`: `RefreshTokensRequestPayload` ; `type`: ``"@@petrus/REFRESH_TOKENS_REQUEST"``  }\> \| `RaceEffect`<`ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> \| `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\>\>, ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\>, [`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`any`\> & `ApiState` & { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & `Partial`<{ `failure`: `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\> = refreshTokens.failure; `success`: `ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> = refreshTokens.success }\> & { `payload`: { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> ; `type`: ``"@@petrus/ACCESS_TOKEN_AVAILABLE"``  }\>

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

`Generator`<`TakeEffect` \| `SelectEffect` \| `PutEffect`<{ `payload`: `RefreshTokensRequestPayload` ; `type`: ``"@@petrus/REFRESH_TOKENS_REQUEST"``  }\> \| `RaceEffect`<`ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> \| `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\>\>, ``null`` \| { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\>, [`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`any`\> & `ApiState` & { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> & `Partial`<{ `failure`: `ActionCreatorWithPayload`<`Error`, ``"@@petrus/REFRESH_TOKENS_FAILURE"``\> = refreshTokens.failure; `success`: `ActionCreatorWithoutPayload`<``"@@petrus/REFRESH_TOKENS_SUCCESS"``\> = refreshTokens.success }\> & { `payload`: { `expiration?`: ``null`` \| `string` ; `token`: `string`  } & `Record`<`string`, `any`\> ; `type`: ``"@@petrus/ACCESS_TOKEN_AVAILABLE"``  }\>

#### Defined in

[src/services/sagas/getAccessToken.ts:63](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/sagas/getAccessToken.ts#L63)

___

### retrieveTokens

▸ **retrieveTokens**(): `Generator`<`PutEffect`<{ `payload`: `undefined` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_REQUEST"``  }\> \| `Generator`<``null`` \| `void` \| `Record`<`string`, `any`\>, `boolean`, `never`\> \| `PutEffect`<{ `payload`: `boolean` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``  }\>, `void`, `boolean`\>

#### Returns

`Generator`<`PutEffect`<{ `payload`: `undefined` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_REQUEST"``  }\> \| `Generator`<``null`` \| `void` \| `Record`<`string`, `any`\>, `boolean`, `never`\> \| `PutEffect`<{ `payload`: `boolean` ; `type`: ``"@@petrus/RETRIEVE_TOKENS_RESOLVE"``  }\>, `void`, `boolean`\>

#### Defined in

[src/modules/tokens/modules/retrieval/sagas/retrieveTokens.ts:80](https://github.com/AckeeCZ/petrus/blob/45471db/src/modules/tokens/modules/retrieval/sagas/retrieveTokens.ts#L80)

___

### withAuthSession

▸ **withAuthSession**<`Fn`\>(`task`): `Generator`<`TakeEffect` \| `CancelEffect` \| `ForkEffect`<`void`\>, `void`, `Task`\>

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

`Generator`<`TakeEffect` \| `CancelEffect` \| `ForkEffect`<`void`\>, `void`, `Task`\>

#### Defined in

[src/services/sagas/withAuthSession.ts:36](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/sagas/withAuthSession.ts#L36)

___

## Redux Selector Functions

### apiSelector

▸ **apiSelector**<`AppState`\>(`state`, `apiKey`): `ApiState`

**`example`**
```ts
import { select } from 'redux-saga/effects';
import { createSelector } from 'reselect';
import { apiSelector, ApiKeys } from '@ackee/petrus';

const fetchUserSelector = createSelector(apiSelector, api => api[ApiKeys.FETCH_USER]);

function* selectFetchUser() {
    const { inProgress, success, error } = yield select(fetchUserSelector);
    // ...
}
```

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

[src/services/selectors/api.ts:21](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/selectors/api.ts#L21)

___

### entitiesSelector

▸ **entitiesSelector**<`AppState`, `User`\>(`state`): [`PetrusEntitiesState`](../wiki/PetrusEntitiesState)<`User`\>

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

[src/services/selectors/entities.ts:21](https://github.com/AckeeCZ/petrus/blob/45471db/src/services/selectors/entities.ts#L21)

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

[src/modules/oAuth/utils/createExpirationDate.ts:26](https://github.com/AckeeCZ/petrus/blob/45471db/src/modules/oAuth/utils/createExpirationDate.ts#L26)
