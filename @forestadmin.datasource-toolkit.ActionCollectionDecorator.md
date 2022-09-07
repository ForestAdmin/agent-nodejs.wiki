# Class: ActionCollectionDecorator

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).ActionCollectionDecorator

## Hierarchy

- `default`

  ↳ **`ActionCollectionDecorator`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#constructor-1)

### Properties

- [childCollection](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#childcollection-1)
- [dataSource](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#datasource-1)

### Accessors

- [name](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#name-1)
- [schema](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#schema-1)

### Methods

- [addAction](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#addaction-1)
- [aggregate](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#aggregate-1)
- [create](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#create-1)
- [delete](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#delete-1)
- [execute](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#execute-1)
- [getForm](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#getform-1)
- [list](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#list-1)
- [markSchemaAsDirty](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#markschemaasdirty-1)
- [refineFilter](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#refinefilter-1)
- [refineSchema](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#refineschema-1)
- [update](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator#update-1)

## Constructors

### constructor

• **new ActionCollectionDecorator**(`childCollection`, `dataSource`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `childCollection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `dataSource` | [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource) |

#### Inherited from

CollectionDecorator.constructor

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:33](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L33)

## Properties

### childCollection

• `Protected` **childCollection**: [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection)

#### Inherited from

CollectionDecorator.childCollection

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:13](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L13)

___

### dataSource

• `Readonly` **dataSource**: [`DataSourceDecorator`](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator)<[`ActionCollectionDecorator`](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator)\>

#### Overrides

CollectionDecorator.dataSource

#### Defined in

[packages/datasource-toolkit/src/decorators/actions/collection.ts:15](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/actions/collection.ts#L15)

## Accessors

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

CollectionDecorator.name

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:29](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L29)

___

### schema

• `get` **schema**(): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Inherited from

CollectionDecorator.schema

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L18)

## Methods

### addAction

▸ **addAction**(`name`, `action`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `action` | [`ActionDefinition`](../wiki/@forestadmin.datasource-toolkit#actiondefinition-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\> |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/decorators/actions/collection.ts:19](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/actions/collection.ts#L19)

___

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:86](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L86)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:60](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L60)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:80](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L80)

___

### execute

▸ **execute**(`caller`, `name`, `data`, `filter`): `Promise`<[`ActionResult`](../wiki/@forestadmin.datasource-toolkit#actionresult-1)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `name` | `string` |
| `data` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |

#### Returns

`Promise`<[`ActionResult`](../wiki/@forestadmin.datasource-toolkit#actionresult-1)\>

#### Overrides

CollectionDecorator.execute

#### Defined in

[packages/datasource-toolkit/src/decorators/actions/collection.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/actions/collection.ts#L24)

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

#### Overrides

CollectionDecorator.getForm

#### Defined in

[packages/datasource-toolkit/src/decorators/actions/collection.ts:48](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/actions/collection.ts#L48)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:64](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L64)

___

### markSchemaAsDirty

▸ `Protected` **markSchemaAsDirty**(): `void`

#### Returns

`void`

#### Inherited from

CollectionDecorator.markSchemaAsDirty

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:97](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L97)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:101](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L101)

___

### refineSchema

▸ `Protected` **refineSchema**(`subSchema`): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Parameters

| Name | Type |
| :------ | :------ |
| `subSchema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1) |

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Overrides

CollectionDecorator.refineSchema

#### Defined in

[packages/datasource-toolkit/src/decorators/actions/collection.ts:81](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/actions/collection.ts#L81)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:74](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L74)
