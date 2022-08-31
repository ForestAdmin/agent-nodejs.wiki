# Interface: Collection

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).Collection

## Implemented by

- [`BaseCollection`](../wiki/@forestadmin.datasource-toolkit.BaseCollection)

## Table of contents

### Accessors

- [dataSource](../wiki/@forestadmin.datasource-toolkit.Collection#datasource-1)
- [name](../wiki/@forestadmin.datasource-toolkit.Collection#name-1)
- [schema](../wiki/@forestadmin.datasource-toolkit.Collection#schema-1)

### Methods

- [aggregate](../wiki/@forestadmin.datasource-toolkit.Collection#aggregate-1)
- [create](../wiki/@forestadmin.datasource-toolkit.Collection#create-1)
- [delete](../wiki/@forestadmin.datasource-toolkit.Collection#delete-1)
- [execute](../wiki/@forestadmin.datasource-toolkit.Collection#execute-1)
- [getForm](../wiki/@forestadmin.datasource-toolkit.Collection#getform-1)
- [list](../wiki/@forestadmin.datasource-toolkit.Collection#list-1)
- [update](../wiki/@forestadmin.datasource-toolkit.Collection#update-1)

## Accessors

### dataSource

• `get` **dataSource**(): [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource)

#### Returns

[`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource)

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/collection.ts#L22)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/collection.ts#L23)

___

### schema

• `get` **schema**(): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/collection.ts#L24)

## Methods

### aggregate

▸ **aggregate**(`caller`, `filter`, `aggregation`, `limit?`): `Promise`<[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |
| `aggregation` | [`Aggregation`](../wiki/@forestadmin.datasource-toolkit.Aggregation) |
| `limit?` | `number` |

#### Returns

`Promise`<[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>[]\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:48](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/collection.ts#L48)

___

### create

▸ **create**(`caller`, `data`): `Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `data` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[] |

#### Returns

`Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:40](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/collection.ts#L40)

___

### delete

▸ **delete**(`caller`, `filter`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |

#### Returns

`Promise`<`void`\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:46](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/collection.ts#L46)

___

### execute

▸ **execute**(`caller`, `name`, `formValues`, `filter?`): `Promise`<[`ActionResult`](../wiki/@forestadmin.datasource-toolkit#actionresult-1)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `name` | `string` |
| `formValues` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) |
| `filter?` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |

#### Returns

`Promise`<[`ActionResult`](../wiki/@forestadmin.datasource-toolkit#actionresult-1)\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:26](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/collection.ts#L26)

___

### getForm

▸ **getForm**(`caller`, `name`, `formValues?`, `filter?`): `Promise`<[`ActionField`](../wiki/@forestadmin.datasource-toolkit.ActionField)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `name` | `string` |
| `formValues?` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) |
| `filter?` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |

#### Returns

`Promise`<[`ActionField`](../wiki/@forestadmin.datasource-toolkit.ActionField)[]\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:33](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/collection.ts#L33)

___

### list

▸ **list**(`caller`, `filter`, `projection`): `Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `filter` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |
| `projection` | [`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection) |

#### Returns

`Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:42](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/collection.ts#L42)

___

### update

▸ **update**(`caller`, `filter`, `patch`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |
| `patch` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) |

#### Returns

`Promise`<`void`\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:44](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/collection.ts#L44)
