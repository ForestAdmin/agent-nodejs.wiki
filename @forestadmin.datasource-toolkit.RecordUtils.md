# Class: RecordUtils

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).RecordUtils

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.RecordUtils#constructor-1)

### Methods

- [getFieldValue](../wiki/@forestadmin.datasource-toolkit.RecordUtils#getfieldvalue-1)
- [getPrimaryKey](../wiki/@forestadmin.datasource-toolkit.RecordUtils#getprimarykey-1)

## Constructors

### constructor

• **new RecordUtils**()

## Methods

### getFieldValue

▸ `Static` **getFieldValue**(`record`, `field`): `unknown`

Get value of field from record

#### Parameters

| Name | Type |
| :------ | :------ |
| `record` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) |
| `field` | `string` |

#### Returns

`unknown`

#### Defined in

[packages/datasource-toolkit/src/utils/record.ts:17](https://github.com/ForestAdmin/agent-nodejs/blob/c775ad1/packages/datasource-toolkit/src/utils/record.ts#L17)

___

### getPrimaryKey

▸ `Static` **getPrimaryKey**(`schema`, `record`): [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid-1)

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1) |
| `record` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) |

#### Returns

[`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid-1)

#### Defined in

[packages/datasource-toolkit/src/utils/record.ts:6](https://github.com/ForestAdmin/agent-nodejs/blob/c775ad1/packages/datasource-toolkit/src/utils/record.ts#L6)
