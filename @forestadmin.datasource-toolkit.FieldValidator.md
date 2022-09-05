# Class: FieldValidator

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).FieldValidator

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.FieldValidator#constructor-1)

### Methods

- [checkEnumValue](../wiki/@forestadmin.datasource-toolkit.FieldValidator#checkenumvalue-1)
- [validate](../wiki/@forestadmin.datasource-toolkit.FieldValidator#validate-1)
- [validateValue](../wiki/@forestadmin.datasource-toolkit.FieldValidator#validatevalue-1)

## Constructors

### constructor

• **new FieldValidator**()

## Methods

### checkEnumValue

▸ `Static` **checkEnumValue**(`type`, `columnSchema`, `enumValue`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`PrimitiveTypes`](../wiki/@forestadmin.datasource-toolkit#primitivetypes-1) \| `ValidationTypes` |
| `columnSchema` | [`ColumnSchema`](../wiki/@forestadmin.datasource-toolkit#columnschema-1) |
| `enumValue` | `unknown` |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/validation/field.ts:77](https://github.com/ForestAdmin/agent-nodejs/blob/9806c0e/packages/datasource-toolkit/src/validation/field.ts#L77)

___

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

[packages/datasource-toolkit/src/validation/field.ts:8](https://github.com/ForestAdmin/agent-nodejs/blob/9806c0e/packages/datasource-toolkit/src/validation/field.ts#L8)

___

### validateValue

▸ `Static` **validateValue**(`field`, `schema`, `value`, `allowedTypes?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `field` | `string` |
| `schema` | [`ColumnSchema`](../wiki/@forestadmin.datasource-toolkit#columnschema-1) |
| `value` | `unknown` |
| `allowedTypes?` | readonly ([`PrimitiveTypes`](../wiki/@forestadmin.datasource-toolkit#primitivetypes-1) \| `ValidationTypes`)[] |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/validation/field.ts:49](https://github.com/ForestAdmin/agent-nodejs/blob/9806c0e/packages/datasource-toolkit/src/validation/field.ts#L49)
