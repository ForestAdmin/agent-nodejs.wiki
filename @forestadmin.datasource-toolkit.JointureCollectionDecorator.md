# Class: JointureCollectionDecorator

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).JointureCollectionDecorator

## Hierarchy

- `default`

  ↳ **`JointureCollectionDecorator`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#constructor)

### Properties

- [childCollection](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#childcollection)
- [dataSource](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#datasource)
- [jointures](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#jointures)

### Accessors

- [name](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#name)
- [schema](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#schema)

### Methods

- [addJointure](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#addjointure)
- [aggregate](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#aggregate)
- [create](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#create)
- [delete](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#delete)
- [execute](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#execute)
- [getForm](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#getform)
- [list](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#list)
- [markSchemaAsDirty](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#markschemaasdirty)
- [refineFilter](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#refinefilter)
- [refineSchema](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#refineschema)
- [update](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator#update)

## Constructors

### constructor

• **new JointureCollectionDecorator**(`childCollection`, `dataSource`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `childCollection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `dataSource` | [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource) |

#### Inherited from

CollectionDecorator.constructor

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:32](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L32)

## Properties

### childCollection

• `Protected` **childCollection**: [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection)

#### Inherited from

CollectionDecorator.childCollection

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L12)

___

### dataSource

• `Readonly` **dataSource**: [`DataSourceDecorator`](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator)<[`JointureCollectionDecorator`](../wiki/@forestadmin.datasource-toolkit.JointureCollectionDecorator)\>

#### Overrides

CollectionDecorator.dataSource

#### Defined in

[packages/datasource-toolkit/src/decorators/jointure/collection.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/jointure/collection.ts#L22)

___

### jointures

• `Protected` **jointures**: `Record`<`string`, [`RelationSchema`](../wiki/@forestadmin.datasource-toolkit#relationschema)\> = `{}`

#### Defined in

[packages/datasource-toolkit/src/decorators/jointure/collection.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/jointure/collection.ts#L23)

## Accessors

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

CollectionDecorator.name

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:28](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L28)

___

### schema

• `get` **schema**(): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema)

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema)

#### Inherited from

CollectionDecorator.schema

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:17](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L17)

## Methods

### addJointure

▸ **addJointure**(`name`, `partialJoint`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `partialJoint` | [`PartialRelationSchema`](../wiki/@forestadmin.datasource-toolkit#partialrelationschema) |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/decorators/jointure/collection.ts:25](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/jointure/collection.ts#L25)

___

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

#### Overrides

CollectionDecorator.aggregate

#### Defined in

[packages/datasource-toolkit/src/decorators/jointure/collection.ts:44](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/jointure/collection.ts#L44)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:49](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L49)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:65](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L65)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:37](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L37)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:43](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L43)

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

[packages/datasource-toolkit/src/decorators/jointure/collection.ts:34](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/jointure/collection.ts#L34)

___

### markSchemaAsDirty

▸ `Protected` **markSchemaAsDirty**(): `void`

#### Returns

`void`

#### Inherited from

CollectionDecorator.markSchemaAsDirty

#### Defined in

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:81](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L81)

___

### refineFilter

▸ `Protected` **refineFilter**(`filter`): `Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |

#### Returns

`Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

#### Overrides

CollectionDecorator.refineFilter

#### Defined in

[packages/datasource-toolkit/src/decorators/jointure/collection.ts:76](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/jointure/collection.ts#L76)

___

### refineSchema

▸ `Protected` **refineSchema**(`subSchema`): [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema)

#### Parameters

| Name | Type |
| :------ | :------ |
| `subSchema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema) |

#### Returns

[`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema)

#### Overrides

CollectionDecorator.refineSchema

#### Defined in

[packages/datasource-toolkit/src/decorators/jointure/collection.ts:66](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/jointure/collection.ts#L66)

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

[packages/datasource-toolkit/src/decorators/collection-decorator.ts:59](https://github.com/ForestAdmin/agent-nodejs/blob/0ccc45e/packages/datasource-toolkit/src/decorators/collection-decorator.ts#L59)
