# Class: BaseCollection

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).BaseCollection

## Implements

- [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection)

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.BaseCollection#constructor-1)

### Properties

- [dataSource](../wiki/@forestadmin.datasource-toolkit.BaseCollection#datasource-1)
- [name](../wiki/@forestadmin.datasource-toolkit.BaseCollection#name-1)
- [schema](../wiki/@forestadmin.datasource-toolkit.BaseCollection#schema-1)

### Methods

- [addAction](../wiki/@forestadmin.datasource-toolkit.BaseCollection#addaction-1)
- [addField](../wiki/@forestadmin.datasource-toolkit.BaseCollection#addfield-1)
- [addFields](../wiki/@forestadmin.datasource-toolkit.BaseCollection#addfields-1)
- [addSegments](../wiki/@forestadmin.datasource-toolkit.BaseCollection#addsegments-1)
- [aggregate](../wiki/@forestadmin.datasource-toolkit.BaseCollection#aggregate-1)
- [create](../wiki/@forestadmin.datasource-toolkit.BaseCollection#create-1)
- [delete](../wiki/@forestadmin.datasource-toolkit.BaseCollection#delete-1)
- [enableCount](../wiki/@forestadmin.datasource-toolkit.BaseCollection#enablecount-1)
- [enableSearch](../wiki/@forestadmin.datasource-toolkit.BaseCollection#enablesearch-1)
- [execute](../wiki/@forestadmin.datasource-toolkit.BaseCollection#execute-1)
- [getForm](../wiki/@forestadmin.datasource-toolkit.BaseCollection#getform-1)
- [list](../wiki/@forestadmin.datasource-toolkit.BaseCollection#list-1)
- [update](../wiki/@forestadmin.datasource-toolkit.BaseCollection#update-1)

## Constructors

### constructor

• **new BaseCollection**(`name`, `datasource`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `datasource` | [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource) |

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:16](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L16)

## Properties

### dataSource

• `Readonly` **dataSource**: [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource) = `null`

#### Implementation of

[Collection](../wiki/@forestadmin.datasource-toolkit.Collection).[dataSource](../wiki/@forestadmin.datasource-toolkit.Collection#datasource-1)

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L12)

___

### name

• `Readonly` **name**: `string` = `null`

#### Implementation of

[Collection](../wiki/@forestadmin.datasource-toolkit.Collection).[name](../wiki/@forestadmin.datasource-toolkit.Collection#name-1)

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:13](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L13)

___

### schema

• `Readonly` **schema**: [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1) = `null`

#### Implementation of

[Collection](../wiki/@forestadmin.datasource-toolkit.Collection).[schema](../wiki/@forestadmin.datasource-toolkit.Collection#schema-1)

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:14](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L14)

## Methods

### addAction

▸ `Protected` **addAction**(`name`, `schema`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `schema` | [`ActionSchema`](../wiki/@forestadmin.datasource-toolkit#actionschema-1) |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:28](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L28)

___

### addField

▸ `Protected` **addField**(`name`, `schema`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `schema` | [`FieldSchema`](../wiki/@forestadmin.datasource-toolkit#fieldschema-1) |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:36](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L36)

___

### addFields

▸ `Protected` **addFields**(`fields`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `fields` | `Object` |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:44](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L44)

___

### addSegments

▸ `Protected` **addSegments**(`segments`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `segments` | `string`[] |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:50](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L50)

___

### aggregate

▸ `Abstract` **aggregate**(`caller`, `filter`, `aggregation`, `limit?`): `Promise`<[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |
| `aggregation` | [`Aggregation`](../wiki/@forestadmin.datasource-toolkit.Aggregation) |
| `limit?` | `number` |

#### Returns

`Promise`<[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>[]\>

#### Implementation of

[Collection](../wiki/@forestadmin.datasource-toolkit.Collection).[aggregate](../wiki/@forestadmin.datasource-toolkit.Collection#aggregate-1)

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:74](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L74)

___

### create

▸ `Abstract` **create**(`caller`, `data`): `Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `data` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[] |

#### Returns

`Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]\>

#### Implementation of

[Collection](../wiki/@forestadmin.datasource-toolkit.Collection).[create](../wiki/@forestadmin.datasource-toolkit.Collection#create-1)

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:62](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L62)

___

### delete

▸ `Abstract` **delete**(`caller`, `filter`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |

#### Returns

`Promise`<`void`\>

#### Implementation of

[Collection](../wiki/@forestadmin.datasource-toolkit.Collection).[delete](../wiki/@forestadmin.datasource-toolkit.Collection#delete-1)

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:72](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L72)

___

### enableCount

▸ `Protected` **enableCount**(): `void`

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:54](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L54)

___

### enableSearch

▸ `Protected` **enableSearch**(): `void`

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:58](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L58)

___

### execute

▸ **execute**(`caller`, `name`): `Promise`<[`ActionResult`](../wiki/@forestadmin.datasource-toolkit#actionresult-1)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `name` | `string` |

#### Returns

`Promise`<[`ActionResult`](../wiki/@forestadmin.datasource-toolkit#actionresult-1)\>

#### Implementation of

[Collection](../wiki/@forestadmin.datasource-toolkit.Collection).[execute](../wiki/@forestadmin.datasource-toolkit.Collection#execute-1)

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:81](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L81)

___

### getForm

▸ **getForm**(): `Promise`<[`ActionField`](../wiki/@forestadmin.datasource-toolkit.ActionField)[]\>

#### Returns

`Promise`<[`ActionField`](../wiki/@forestadmin.datasource-toolkit.ActionField)[]\>

#### Implementation of

[Collection](../wiki/@forestadmin.datasource-toolkit.Collection).[getForm](../wiki/@forestadmin.datasource-toolkit.Collection#getform-1)

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:89](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L89)

___

### list

▸ `Abstract` **list**(`caller`, `filter`, `projection`): `Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `filter` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |
| `projection` | [`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection) |

#### Returns

`Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]\>

#### Implementation of

[Collection](../wiki/@forestadmin.datasource-toolkit.Collection).[list](../wiki/@forestadmin.datasource-toolkit.Collection#list-1)

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:64](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L64)

___

### update

▸ `Abstract` **update**(`caller`, `filter`, `patch`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |
| `patch` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) |

#### Returns

`Promise`<`void`\>

#### Implementation of

[Collection](../wiki/@forestadmin.datasource-toolkit.Collection).[update](../wiki/@forestadmin.datasource-toolkit.Collection#update-1)

#### Defined in

[packages/datasource-toolkit/src/base-collection.ts:70](https://github.com/ForestAdmin/agent-nodejs/blob/7f0e863/packages/datasource-toolkit/src/base-collection.ts#L70)
