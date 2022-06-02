# Interface: PetrusEntitiesState<User\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `User` | extends [`PetrusUser`](../wiki/Exports#petrususer) |

## Table of contents

### Properties

- [flowType](../wiki/PetrusEntitiesState#flowtype)
- [sessionState](../wiki/PetrusEntitiesState#sessionstate)
- [tokens](../wiki/PetrusEntitiesState#tokens)
- [tokensPersistence](../wiki/PetrusEntitiesState#tokenspersistence)
- [user](../wiki/PetrusEntitiesState#user)

## Properties

### flowType

• **flowType**: [`FlowType`](../wiki/FlowType)

**`initial`** FlowType.INDETERMINATE

#### Defined in

[src/types/index.ts:252](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/types/index.ts#L252)

___

### sessionState

• **sessionState**: ``null`` \| [`AuthSession`](../wiki/AuthSession)

**`initial`** null

#### Defined in

[src/types/index.ts:247](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/types/index.ts#L247)

___

### tokens

• **tokens**: ``null`` \| [`PetrusTokens`](../wiki/Exports#petrustokens)

**`initial`** null

#### Defined in

[src/types/index.ts:242](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/types/index.ts#L242)

___

### tokensPersistence

• **tokensPersistence**: [`TokensPersistence`](../wiki/TokensPersistence)

**`initial`** TokensPersistence.LOCAL

#### Defined in

[src/types/index.ts:232](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/types/index.ts#L232)

___

### user

• **user**: ``null`` \| `User`

**`initial`** null

#### Defined in

[src/types/index.ts:237](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/types/index.ts#L237)
