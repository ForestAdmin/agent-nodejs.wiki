# Class: SortEmulateCollectionDecorator

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).SortEmulateCollectionDecorator

## Hierarchy

- `default`

  ↳ **`SortEmulateCollectionDecorator`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#constructor)

### Properties

- [childCollection](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#childcollection)
- [dataSource](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#datasource)

### Accessors

- [name](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#name)
- [schema](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#schema)

### Methods

- [aggregate](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#aggregate)
- [create](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#create)
- [delete](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#delete)
- [emulateFieldSorting](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#emulatefieldsorting)
- [execute](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#execute)
- [getForm](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#getform)
- [list](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#list)
- [markSchemaAsDirty](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#markschemaasdirty)
- [refineFilter](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#refinefilter)
- [refineSchema](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#refineschema)
- [replaceFieldSorting](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#replacefieldsorting)
- [update](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator#update)

## Constructors

### constructor

• **new SortEmulateCollectionDecorator**(`childCollection`, `dataSource`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `childCollection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `dataSource` | [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource) |

#### Inherited from

CollectionDecorator.constructor

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:32](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L32)

## Properties

### childCollection

• `Protected` **childCollection**: [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection)

#### Inherited from

CollectionDecorator.childCollection

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L12)

___

### dataSource

• `Readonly` **dataSource**: [`DataSourceDecorator`](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator)<[`SortEmulateCollectionDecorator`](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator)\>

#### Overrides

CollectionDecorator.dataSource

#### Defined in

[packages/datasource-toolkit/src/decorators/sort-emulate/collection.ts:19](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/sort-emulate/collection.ts#L19)

## Accessors

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

CollectionDecorator.name

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:28](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L28)

___

### schema

• `get` **schema**(): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema)

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema)

#### Inherited from

CollectionDecorator.schema

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:17](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L17)

## Methods

### aggregate

▸ **aggregate**(`filter`, `aggregation`, `limit?`): `Promise`<[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |
| `aggregation` | [`Aggregation`](../wiki/@forestadmin.datasource-toolkit.Aggregation) |
| `limit?` | `number` |

#### Returns

`Promise`<[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult)[]\>

#### Inherited from

CollectionDecorator.aggregate

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:71](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L71)

___

### create

▸ **create**(`data`): `Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata)[] |

#### Returns

`Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata)[]\>

#### Inherited from

CollectionDecorator.create

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:49](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L49)

___

### delete

▸ **delete**(`filter`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |

#### Returns

`Promise`<`void`\>

#### Inherited from

CollectionDecorator.delete

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:65](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L65)

___

### emulateFieldSorting

▸ **emulateFieldSorting**(`name`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/decorators/sort-emulate/collection.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/sort-emulate/collection.ts#L22)

___

### execute

▸ **execute**(`name`, `data`, `filter?`): `Promise`<[`ActionResult`](../wiki/@forestadmin.datasource-toolkit#actionresult)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `data` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata) |
| `filter?` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |

#### Returns

`Promise`<[`ActionResult`](../wiki/@forestadmin.datasource-toolkit#actionresult)\>

#### Inherited from

CollectionDecorator.execute

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:37](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L37)

___

### getForm

▸ **getForm**(`name`, `data?`, `filter?`): `Promise`<[`ActionField`](../wiki/@forestadmin.datasource-toolkit.ActionField)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `data?` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata) |
| `filter?` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |

#### Returns

`Promise`<[`ActionField`](../wiki/@forestadmin.datasource-toolkit.ActionField)[]\>

#### Inherited from

CollectionDecorator.getForm

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:43](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L43)

___

### list

▸ **list**(`filter`, `projection`): `Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |
| `projection` | [`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection) |

#### Returns

`Promise`<[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata)[]\>

#### Overrides

CollectionDecorator.list

#### Defined in

[packages/datasource-toolkit/src/decorators/sort-emulate/collection.ts:36](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/sort-emulate/collection.ts#L36)

___

### markSchemaAsDirty

▸ `Protected` **markSchemaAsDirty**(): `void`

#### Returns

`void`

#### Inherited from

CollectionDecorator.markSchemaAsDirty

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:81](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L81)

___

### refineFilter

▸ `Protected` **refineFilter**(`filter?`): `Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter?` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |

#### Returns

`Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

#### Inherited from

CollectionDecorator.refineFilter

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:85](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L85)

___

### refineSchema

▸ `Protected` **refineSchema**(`childSchema`): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema)

#### Parameters

| Name | Type |
| :------ | :------ |
| `childSchema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema) |

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema)

#### Overrides

CollectionDecorator.refineSchema

#### Defined in

[packages/datasource-toolkit/src/decorators/sort-emulate/collection.ts:67](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/sort-emulate/collection.ts#L67)

___

### replaceFieldSorting

▸ **replaceFieldSorting**(`name`, `equivalentSort`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `equivalentSort` | [`PlainSortClause`](../wiki/@forestadmin.datasource-toolkit#plainsortclause)[] |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/decorators/sort-emulate/collection.ts:26](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/sort-emulate/collection.ts#L26)

___

### update

▸ **update**(`filter`, `patch`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |
| `patch` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata) |

#### Returns

`Promise`<`void`\>

#### Inherited from

CollectionDecorator.update

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:59](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L59)
