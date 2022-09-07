# Class: FieldValidator

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).FieldValidator

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.FieldValidator#constructor-1)

### Methods

- [validate](../wiki/@forestadmin.datasource-toolkit.FieldValidator#validate-1)
- [validateValue](../wiki/@forestadmin.datasource-toolkit.FieldValidator#validatevalue-1)

## Constructors

### constructor

• **new FieldValidator**()

## Methods

### validate

▸ `Static` **validate**(`collection`, `field`, `values?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `field` | `string` |
| `values?` | `unknown`[] |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/validation/field.ts:8](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/validation/field.ts#L8)

___

### validateValue

▸ `Static` **validateValue**(`field`, `schema`, `value`, `allowedTypes?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `field` | `string` |
| `schema` | [`ColumnSchema`](../wiki/@forestadmin.datasource-toolkit#columnschema-1) |
| `value` | `unknown` |
| `allowedTypes` | readonly ([`PrimitiveTypes`](../wiki/@forestadmin.datasource-toolkit#primitivetypes-1) \| `ValidationTypes`)[] |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/validation/field.ts:54](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/validation/field.ts#L54)
