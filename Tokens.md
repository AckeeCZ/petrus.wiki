# Interface: Tokens

## Table of contents

### Properties

- [accessToken](../wiki/Tokens#accesstoken)
- [refreshToken](../wiki/Tokens#refreshtoken)

## Properties

### accessToken

• **accessToken**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `expiration?` | ``null`` \| `string` | If `expiration` is omitted, then petrus won't automatically refresh the access token. |
| `token` | `string` | - |

#### Defined in

[types/index.ts:37](https://github.com/AckeeCZ/petrus/blob/329f3fb/src/types/index.ts#L37)

___

### refreshToken

• `Optional` **refreshToken**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `token` | `string` |

#### Defined in

[types/index.ts:45](https://github.com/AckeeCZ/petrus/blob/329f3fb/src/types/index.ts#L45)
