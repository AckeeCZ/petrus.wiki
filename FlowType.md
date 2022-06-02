# Enumeration: FlowType

## Table of contents

### Enumeration Members

- [ANONYMOUS](../wiki/FlowType#anonymous)
- [AUTHENTICATED](../wiki/FlowType#authenticated)
- [INDETERMINATE](../wiki/FlowType#indeterminate)

## Enumeration Members

### ANONYMOUS

• **ANONYMOUS**

Access token isn't avail. or valid, or auth. user isn't avail.

#### Defined in

[src/constants/index.ts:23](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/constants/index.ts#L23)

___

### AUTHENTICATED

• **AUTHENTICATED**

Access token is avail. and valid, and auth. user is avail.

#### Defined in

[src/constants/index.ts:27](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/constants/index.ts#L27)

___

### INDETERMINATE

• **INDETERMINATE**

Auth user and access token might be available – `flowType` hasn't been resolved yet.

#### Defined in

[src/constants/index.ts:19](https://github.com/AckeeCZ/petrus/blob/c82cbe2/src/constants/index.ts#L19)
