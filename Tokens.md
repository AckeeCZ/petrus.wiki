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

[types/index.ts:26](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L26)

___

### refreshToken

• `Optional` **refreshToken**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `token` | `string` |

#### Defined in

[types/index.ts:34](https://github.com/AckeeCZ/petrus/blob/e0f76a8/src/types/index.ts#L34)
