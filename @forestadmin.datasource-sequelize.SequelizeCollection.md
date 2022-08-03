# Class: SequelizeCollection

[@forestadmin/datasource-sequelize](../wiki/@forestadmin.datasource-sequelize).SequelizeCollection

## Hierarchy

- `default`

  ↳ **`SequelizeCollection`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#constructor-1)

### Properties

- [dataSource](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#datasource-1)
- [model](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#model-1)
- [name](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#name-1)
- [schema](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#schema-1)

### Methods

- [addAction](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#addaction-1)
- [addField](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#addfield-1)
- [addFields](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#addfields-1)
- [addSegments](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#addsegments-1)
- [aggregate](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#aggregate-1)
- [create](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#create-1)
- [delete](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#delete-1)
- [enableCount](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#enablecount-1)
- [enableSearch](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#enablesearch-1)
- [execute](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#execute-1)
- [getForm](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#getform-1)
- [list](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#list-1)
- [update](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection#update-1)

## Constructors

### constructor

• **new SequelizeCollection**(`name`, `datasource`, `model`, `logger?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `datasource` | `DataSource` |
| `model` | `ModelDefined`<`any`, `any`\> |
| `logger?` | `Logger` |

#### Overrides

BaseCollection.constructor

#### Defined in

[packages/datasource-sequelize/src/collection.ts:30](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-sequelize/src/collection.ts#L30)

## Properties

### dataSource

• `Readonly` **dataSource**: `DataSource`

#### Inherited from

BaseCollection.dataSource

#### Defined in

packages/datasource-toolkit/dist/src/base-collection.d.ts:11

___

### model

• `Protected` **model**: `ModelDefined`<`any`, `any`\>

#### Defined in

[packages/datasource-sequelize/src/collection.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-sequelize/src/collection.ts#L23)

___

### name

• `Readonly` **name**: `string`

#### Inherited from

BaseCollection.name

#### Defined in

packages/datasource-toolkit/dist/src/base-collection.d.ts:12

___

### schema

• `Readonly` **schema**: `CollectionSchema`

#### Inherited from

BaseCollection.schema

#### Defined in

packages/datasource-toolkit/dist/src/base-collection.d.ts:13

## Methods

### addAction

▸ `Protected` **addAction**(`name`, `schema`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `schema` | `ActionSchema` |

#### Returns

`void`

#### Inherited from

BaseCollection.addAction

#### Defined in

packages/datasource-toolkit/dist/src/base-collection.d.ts:15

___

### addField

▸ `Protected` **addField**(`name`, `schema`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `schema` | `FieldSchema` |

#### Returns

`void`

#### Inherited from

BaseCollection.addField

#### Defined in

packages/datasource-toolkit/dist/src/base-collection.d.ts:16

___

### addFields

▸ `Protected` **addFields**(`fields`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `fields` | `Object` |

#### Returns

`void`

#### Inherited from

BaseCollection.addFields

#### Defined in

packages/datasource-toolkit/dist/src/base-collection.d.ts:17

___

### addSegments

▸ `Protected` **addSegments**(`segments`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `segments` | `string`[] |

#### Returns

`void`

#### Inherited from

BaseCollection.addSegments

#### Defined in

packages/datasource-toolkit/dist/src/base-collection.d.ts:20

___

### aggregate

▸ **aggregate**(`caller`, `filter`, `aggregation`, `limit?`): `Promise`<`AggregateResult`<`TSchema`, `string`\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | `Caller` |
| `filter` | `default` |
| `aggregation` | `default` |
| `limit?` | `number` |

#### Returns

`Promise`<`AggregateResult`<`TSchema`, `string`\>[]\>

#### Overrides

BaseCollection.aggregate

#### Defined in

[packages/datasource-sequelize/src/collection.ts:112](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-sequelize/src/collection.ts#L112)

___

### create

▸ **create**(`caller`, `data`): `Promise`<`RecordData`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | `Caller` |
| `data` | `RecordData`[] |

#### Returns

`Promise`<`RecordData`[]\>

#### Overrides

BaseCollection.create

#### Defined in

[packages/datasource-sequelize/src/collection.ts:55](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-sequelize/src/collection.ts#L55)

___

### delete

▸ **delete**(`caller`, `filter`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | `Caller` |
| `filter` | `default` |

#### Returns

`Promise`<`void`\>

#### Overrides

BaseCollection.delete

#### Defined in

[packages/datasource-sequelize/src/collection.ts:104](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-sequelize/src/collection.ts#L104)

___

### enableCount

▸ `Protected` **enableCount**(): `void`

#### Returns

`void`

#### Inherited from

BaseCollection.enableCount

#### Defined in

packages/datasource-toolkit/dist/src/base-collection.d.ts:21

___

### enableSearch

▸ `Protected` **enableSearch**(): `void`

#### Returns

`void`

#### Inherited from

BaseCollection.enableSearch

#### Defined in

packages/datasource-toolkit/dist/src/base-collection.d.ts:22

___

### execute

▸ **execute**(`caller`, `name`): `Promise`<`ActionResult`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | `Caller` |
| `name` | `string` |

#### Returns

`Promise`<`ActionResult`\>

#### Inherited from

BaseCollection.execute

#### Defined in

packages/datasource-toolkit/dist/src/base-collection.d.ts:28

___

### getForm

▸ **getForm**(): `Promise`<`ActionField`[]\>

#### Returns

`Promise`<`ActionField`[]\>

#### Inherited from

BaseCollection.getForm

#### Defined in

packages/datasource-toolkit/dist/src/base-collection.d.ts:29

___

### list

▸ **list**(`caller`, `filter`, `projection`): `Promise`<`RecordData`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | `Caller` |
| `filter` | `default` |
| `projection` | `default` |

#### Returns

`Promise`<`RecordData`[]\>

#### Overrides

BaseCollection.list

#### Defined in

[packages/datasource-sequelize/src/collection.ts:61](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-sequelize/src/collection.ts#L61)

___

### update

▸ **update**(`caller`, `filter`, `patch`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | `Caller` |
| `filter` | `default` |
| `patch` | `RecordData` |

#### Returns

`Promise`<`void`\>

#### Overrides

BaseCollection.update

#### Defined in

[packages/datasource-sequelize/src/collection.ts:95](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-sequelize/src/collection.ts#L95)
