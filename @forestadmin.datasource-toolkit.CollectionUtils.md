# Class: CollectionUtils

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).CollectionUtils

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#constructor-1)

### Methods

- [aggregateRelation](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#aggregaterelation-1)
- [getFieldSchema](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#getfieldschema-1)
- [getInverseRelation](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#getinverserelation-1)
- [getThroughOrigin](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#getthroughorigin-1)
- [getThroughTarget](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#getthroughtarget-1)
- [getValue](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#getvalue-1)
- [listRelation](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#listrelation-1)

## Constructors

### constructor

• **new CollectionUtils**()

## Methods

### aggregateRelation

▸ `Static` **aggregateRelation**(`collection`, `id`, `relationName`, `caller`, `foreignFilter`, `aggregation`, `limit?`): `Promise`<[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `id` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid-1) |
| `relationName` | `string` |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `foreignFilter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |
| `aggregation` | [`Aggregation`](../wiki/@forestadmin.datasource-toolkit.Aggregation) |
| `limit?` | `number` |

#### Returns

`Promise`<[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>[]\>

#### Defined in

[packages/datasource-toolkit/src/utils/collection.ts:154](https://github.com/ForestAdmin/agent-nodejs/blob/9806c0e/packages/datasource-toolkit/src/utils/collection.ts#L154)

___

### getFieldSchema

▸ `Static` **getFieldSchema**(`collection`, `path`): [`FieldSchema`](../wiki/@forestadmin.datasource-toolkit#fieldschema-1)

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `path` | `string` |

#### Returns

[`FieldSchema`](../wiki/@forestadmin.datasource-toolkit#fieldschema-1)

#### Defined in

[packages/datasource-toolkit/src/utils/collection.ts:14](https://github.com/ForestAdmin/agent-nodejs/blob/9806c0e/packages/datasource-toolkit/src/utils/collection.ts#L14)

___

### getInverseRelation

▸ `Static` **getInverseRelation**(`collection`, `relationName`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `relationName` | `string` |

#### Returns

`string`

#### Defined in

[packages/datasource-toolkit/src/utils/collection.ts:43](https://github.com/ForestAdmin/agent-nodejs/blob/9806c0e/packages/datasource-toolkit/src/utils/collection.ts#L43)

___

### getThroughOrigin

▸ `Static` **getThroughOrigin**(`collection`, `relationName`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `relationName` | `string` |

#### Returns

`string`

#### Defined in

[packages/datasource-toolkit/src/utils/collection.ts:75](https://github.com/ForestAdmin/agent-nodejs/blob/9806c0e/packages/datasource-toolkit/src/utils/collection.ts#L75)

___

### getThroughTarget

▸ `Static` **getThroughTarget**(`collection`, `relationName`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `relationName` | `string` |

#### Returns

`string`

#### Defined in

[packages/datasource-toolkit/src/utils/collection.ts:94](https://github.com/ForestAdmin/agent-nodejs/blob/9806c0e/packages/datasource-toolkit/src/utils/collection.ts#L94)

___

### getValue

▸ `Static` **getValue**(`collection`, `caller`, `id`, `field`): `Promise`<`unknown`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `id` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid-1) |
| `field` | `string` |

#### Returns

`Promise`<`unknown`\>

#### Defined in

[packages/datasource-toolkit/src/utils/collection.ts:204](https://github.com/ForestAdmin/agent-nodejs/blob/9806c0e/packages/datasource-toolkit/src/utils/collection.ts#L204)

___

### listRelation

▸ `Static` **listRelation**(`collection`, `id`, `relationName`, `caller`, `foreignFilter`, `projection`): `Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `id` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid-1) |
| `relationName` | `string` |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `foreignFilter` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |
| `projection` | [`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection) |

#### Returns

`Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]\>

#### Defined in

[packages/datasource-toolkit/src/utils/collection.ts:113](https://github.com/ForestAdmin/agent-nodejs/blob/9806c0e/packages/datasource-toolkit/src/utils/collection.ts#L113)
