# Class: CollectionUtils

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).CollectionUtils

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#constructor)

### Methods

- [aggregateRelation](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#aggregaterelation)
- [getFieldSchema](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#getfieldschema)
- [getInverseRelation](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#getinverserelation)
- [getValue](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#getvalue)
- [listRelation](../wiki/@forestadmin.datasource-toolkit.CollectionUtils#listrelation)

## Constructors

### constructor

• **new CollectionUtils**()

## Methods

### aggregateRelation

▸ `Static` **aggregateRelation**(`collection`, `id`, `relationName`, `foreignFilter`, `aggregation`, `limit?`): `Promise`<[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `id` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid) |
| `relationName` | `string` |
| `foreignFilter` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |
| `aggregation` | [`Aggregation`](../wiki/@forestadmin.datasource-toolkit.Aggregation) |
| `limit?` | `number` |

#### Returns

`Promise`<[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult)[]\>

#### Defined in

[packages/datasource-toolkit/src/utils/collection.ts:106](https://github.com/ForestAdmin/agent-nodejs/blob/04cc0f5/packages/datasource-toolkit/src/utils/collection.ts#L106)

___

### getFieldSchema

▸ `Static` **getFieldSchema**(`collection`, `path`): [`FieldSchema`](../wiki/@forestadmin.datasource-toolkit#fieldschema)

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `path` | `string` |

#### Returns

[`FieldSchema`](../wiki/@forestadmin.datasource-toolkit#fieldschema)

#### Defined in

[packages/datasource-toolkit/src/utils/collection.ts:13](https://github.com/ForestAdmin/agent-nodejs/blob/04cc0f5/packages/datasource-toolkit/src/utils/collection.ts#L13)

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

[packages/datasource-toolkit/src/utils/collection.ts:42](https://github.com/ForestAdmin/agent-nodejs/blob/04cc0f5/packages/datasource-toolkit/src/utils/collection.ts#L42)

___

### getValue

▸ `Static` **getValue**(`collection`, `id`, `field`): `Promise`<`unknown`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `id` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid) |
| `field` | `string` |

#### Returns

`Promise`<`unknown`\>

#### Defined in

[packages/datasource-toolkit/src/utils/collection.ts:147](https://github.com/ForestAdmin/agent-nodejs/blob/04cc0f5/packages/datasource-toolkit/src/utils/collection.ts#L147)

___

### listRelation

▸ `Static` **listRelation**(`collection`, `id`, `relationName`, `foreignFilter`, `projection`): `Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `id` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid) |
| `relationName` | `string` |
| `foreignFilter` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |
| `projection` | [`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection) |

#### Returns

`Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata)[]\>

#### Defined in

[packages/datasource-toolkit/src/utils/collection.ts:74](https://github.com/ForestAdmin/agent-nodejs/blob/04cc0f5/packages/datasource-toolkit/src/utils/collection.ts#L74)
