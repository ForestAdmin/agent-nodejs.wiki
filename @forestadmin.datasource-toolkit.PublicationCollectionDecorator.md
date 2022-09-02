# Class: PublicationCollectionDecorator

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).PublicationCollectionDecorator

This decorator allows hiding fields

## Hierarchy

- `default`

  ↳ **`PublicationCollectionDecorator`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#constructor-1)

### Properties

- [childCollection](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#childcollection-1)
- [dataSource](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#datasource-1)

### Accessors

- [name](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#name-1)
- [schema](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#schema-1)

### Methods

- [aggregate](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#aggregate-1)
- [changeFieldVisibility](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#changefieldvisibility-1)
- [create](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#create-1)
- [delete](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#delete-1)
- [execute](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#execute-1)
- [getForm](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#getform-1)
- [list](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#list-1)
- [markSchemaAsDirty](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#markschemaasdirty-1)
- [refineFilter](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#refinefilter-1)
- [refineSchema](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#refineschema-1)
- [update](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator#update-1)

## Constructors

### constructor

• **new PublicationCollectionDecorator**(`childCollection`, `dataSource`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `childCollection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `dataSource` | [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource) |

#### Inherited from

CollectionDecorator.constructor

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:33](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L33)

## Properties

### childCollection

• `Protected` **childCollection**: [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection)

#### Inherited from

CollectionDecorator.childCollection

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:13](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L13)

___

### dataSource

• `Readonly` **dataSource**: [`DataSourceDecorator`](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator)<[`PublicationCollectionDecorator`](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator)\>

#### Overrides

CollectionDecorator.dataSource

#### Defined in

[packages/datasource-toolkit/src/decorators/publication/collection.ts:9](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/publication/collection.ts#L9)

## Accessors

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

CollectionDecorator.name

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:29](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L29)

___

### schema

• `get` **schema**(): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Inherited from

CollectionDecorator.schema

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L18)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:86](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L86)

___

### changeFieldVisibility

▸ **changeFieldVisibility**(`name`, `visible`): `void`

Show/hide fields from the schema

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `visible` | `boolean` |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/decorators/publication/collection.ts:13](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/publication/collection.ts#L13)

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

#### Overrides

CollectionDecorator.create

#### Defined in

[packages/datasource-toolkit/src/decorators/publication/collection.ts:29](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/publication/collection.ts#L29)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:80](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L80)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:38](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L38)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:49](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L49)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:64](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L64)

___

### markSchemaAsDirty

▸ `Protected` **markSchemaAsDirty**(): `void`

#### Returns

`void`

#### Inherited from

CollectionDecorator.markSchemaAsDirty

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:97](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L97)

___

### refineFilter

▸ `Protected` **refineFilter**(`caller`, `filter?`): `Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `filter?` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |

#### Returns

`Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

#### Inherited from

CollectionDecorator.refineFilter

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:101](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L101)

___

### refineSchema

▸ `Protected` **refineSchema**(`childSchema`): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Parameters

| Name | Type |
| :------ | :------ |
| `childSchema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1) |

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Overrides

CollectionDecorator.refineSchema

#### Defined in

[packages/datasource-toolkit/src/decorators/publication/collection.ts:41](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/publication/collection.ts#L41)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:74](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L74)
