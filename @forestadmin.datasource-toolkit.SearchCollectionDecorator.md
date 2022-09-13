# Class: SearchCollectionDecorator

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).SearchCollectionDecorator

## Hierarchy

- `default`

  ↳ **`SearchCollectionDecorator`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#constructor-1)

### Properties

- [childCollection](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#childcollection-1)
- [dataSource](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#datasource-1)
- [replacer](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#replacer-1)

### Accessors

- [name](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#name-1)
- [schema](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#schema-1)

### Methods

- [aggregate](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#aggregate-1)
- [create](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#create-1)
- [delete](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#delete-1)
- [execute](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#execute-1)
- [getForm](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#getform-1)
- [list](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#list-1)
- [markSchemaAsDirty](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#markschemaasdirty-1)
- [refineFilter](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#refinefilter-1)
- [refineSchema](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#refineschema-1)
- [replaceSearch](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#replacesearch-1)
- [update](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator#update-1)

## Constructors

### constructor

• **new SearchCollectionDecorator**(`childCollection`, `dataSource`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `childCollection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `dataSource` | [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource) |

#### Inherited from

CollectionDecorator.constructor

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:33](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L33)

## Properties

### childCollection

• `Protected` **childCollection**: [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection)

#### Inherited from

CollectionDecorator.childCollection

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:13](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L13)

___

### dataSource

• `Readonly` **dataSource**: [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource)

#### Inherited from

CollectionDecorator.dataSource

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L12)

___

### replacer

• **replacer**: [`SearchDefinition`](../wiki/@forestadmin.datasource-toolkit#searchdefinition-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\> = `null`

#### Defined in

[packages/datasource-toolkit/src/decorators/search/collection.ts:16](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/search/collection.ts#L16)

## Accessors

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

CollectionDecorator.name

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:29](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L29)

___

### schema

• `get` **schema**(): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Inherited from

CollectionDecorator.schema

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L18)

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

#### Inherited from

CollectionDecorator.aggregate

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:86](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L86)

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

#### Inherited from

CollectionDecorator.create

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:60](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L60)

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

#### Inherited from

CollectionDecorator.delete

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:80](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L80)

___

### execute

▸ **execute**(`caller`, `name`, `data`, `filter?`): `Promise`<[`ActionResult`](../wiki/@forestadmin.datasource-toolkit#actionresult-1)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `name` | `string` |
| `data` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) |
| `filter?` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |

#### Returns

`Promise`<[`ActionResult`](../wiki/@forestadmin.datasource-toolkit#actionresult-1)\>

#### Inherited from

CollectionDecorator.execute

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:38](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L38)

___

### getForm

▸ **getForm**(`caller`, `name`, `data?`, `filter?`): `Promise`<[`ActionField`](../wiki/@forestadmin.datasource-toolkit.ActionField)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `name` | `string` |
| `data?` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) |
| `filter?` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |

#### Returns

`Promise`<[`ActionField`](../wiki/@forestadmin.datasource-toolkit.ActionField)[]\>

#### Inherited from

CollectionDecorator.getForm

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:49](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L49)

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

#### Inherited from

CollectionDecorator.list

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:64](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L64)

___

### markSchemaAsDirty

▸ `Protected` **markSchemaAsDirty**(): `void`

#### Returns

`void`

#### Inherited from

CollectionDecorator.markSchemaAsDirty

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:97](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L97)

___

### refineFilter

▸ **refineFilter**(`caller`, `filter?`): `Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `filter?` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |

#### Returns

`Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

#### Overrides

CollectionDecorator.refineFilter

#### Defined in

[packages/datasource-toolkit/src/decorators/search/collection.ts:26](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/search/collection.ts#L26)

___

### refineSchema

▸ **refineSchema**(`subSchema`): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Parameters

| Name | Type |
| :------ | :------ |
| `subSchema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1) |

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Overrides

CollectionDecorator.refineSchema

#### Defined in

[packages/datasource-toolkit/src/decorators/search/collection.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/search/collection.ts#L22)

___

### replaceSearch

▸ **replaceSearch**(`replacer`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `replacer` | [`SearchDefinition`](../wiki/@forestadmin.datasource-toolkit#searchdefinition-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\> |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/decorators/search/collection.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/search/collection.ts#L18)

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

#### Inherited from

CollectionDecorator.update

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:74](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L74)
