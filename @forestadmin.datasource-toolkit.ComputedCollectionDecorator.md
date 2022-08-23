# Class: ComputedCollectionDecorator

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).ComputedCollectionDecorator

Decorator injects computed fields

## Hierarchy

- `default`

  ↳ **`ComputedCollectionDecorator`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#constructor-1)

### Properties

- [childCollection](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#childcollection-1)
- [computeds](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#computeds-1)
- [dataSource](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#datasource-1)

### Accessors

- [name](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#name-1)
- [schema](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#schema-1)

### Methods

- [aggregate](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#aggregate-1)
- [create](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#create-1)
- [delete](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#delete-1)
- [execute](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#execute-1)
- [getForm](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#getform-1)
- [list](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#list-1)
- [markSchemaAsDirty](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#markschemaasdirty-1)
- [refineFilter](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#refinefilter-1)
- [refineSchema](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#refineschema-1)
- [registerComputed](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#registercomputed-1)
- [update](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator#update-1)

## Constructors

### constructor

• **new ComputedCollectionDecorator**(`childCollection`, `dataSource`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `childCollection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `dataSource` | [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource) |

#### Inherited from

CollectionDecorator.constructor

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:33](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L33)

## Properties

### childCollection

• `Protected` **childCollection**: [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection)

#### Inherited from

CollectionDecorator.childCollection

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:13](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L13)

___

### computeds

• `Protected` **computeds**: `Record`<`string`, [`ComputedDefinition`](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>\> = `{}`

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/collection.ts:19](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/computed/collection.ts#L19)

___

### dataSource

• `Readonly` **dataSource**: [`DataSourceDecorator`](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator)<[`ComputedCollectionDecorator`](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator)\>

#### Overrides

CollectionDecorator.dataSource

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/collection.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/computed/collection.ts#L18)

## Accessors

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

CollectionDecorator.name

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:29](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L29)

___

### schema

• `get` **schema**(): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)

#### Inherited from

CollectionDecorator.schema

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L18)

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

#### Overrides

CollectionDecorator.aggregate

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/collection.ts:58](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/computed/collection.ts#L58)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:60](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L60)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:80](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L80)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:38](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L38)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:49](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L49)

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

#### Overrides

CollectionDecorator.list

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/collection.ts:46](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/computed/collection.ts#L46)

___

### markSchemaAsDirty

▸ `Protected` **markSchemaAsDirty**(): `void`

#### Returns

`void`

#### Inherited from

CollectionDecorator.markSchemaAsDirty

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:97](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L97)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:101](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L101)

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

[packages/datasource-toolkit/src/decorators/computed/collection.ts:77](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/computed/collection.ts#L77)

___

### registerComputed

▸ **registerComputed**(`name`, `computed`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `computed` | [`ComputedDefinition`](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\> |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/collection.ts:32](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/computed/collection.ts#L32)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:74](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L74)
