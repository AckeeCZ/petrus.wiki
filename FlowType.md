# Enumeration: FlowType

`FlowType` gives you current high-level auth. state.

 -   `FlowType.INDETERMINATE` - Flow type hasn't been determined yet. Tokens retrieval is in process.
 -   `FlowType.ANONYMOUS`
     -   Tokens retrieval was completed, but no tokens has been found.
     -   Or auth session ended - `AUTH_SESSION_END` action was dispatched.
 -   `FlowType.AUTHENTICATED` - `AUTH_SESSION_START` action was dispatched, so valid tokens are available, authorized user successfully fetched.

**Such a variable is useful for deciding between auth. and non-auth. endpoints.**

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

[src/constants/index.ts:49](https://github.com/AckeeCZ/petrus/blob/45471db/src/constants/index.ts#L49)

___

### AUTHENTICATED

• **AUTHENTICATED**

Access token is avail. and valid, and auth. user is avail.

#### Defined in

[src/constants/index.ts:53](https://github.com/AckeeCZ/petrus/blob/45471db/src/constants/index.ts#L53)

___

### INDETERMINATE

• **INDETERMINATE**

Auth user and access token might be available – `flowType` hasn't been resolved yet.

#### Defined in

[src/constants/index.ts:45](https://github.com/AckeeCZ/petrus/blob/45471db/src/constants/index.ts#L45)
