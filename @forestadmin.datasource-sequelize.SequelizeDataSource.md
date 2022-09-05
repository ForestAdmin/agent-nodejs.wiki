# Class: SequelizeDataSource

[@forestadmin/datasource-sequelize](../wiki/@forestadmin.datasource-sequelize).SequelizeDataSource

## Hierarchy

- `default`<[`SequelizeCollection`](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection)\>

  ↳ **`SequelizeDataSource`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-sequelize.SequelizeDataSource#constructor-1)

### Properties

- [\_collections](../wiki/@forestadmin.datasource-sequelize.SequelizeDataSource#_collections-1)
- [sequelize](../wiki/@forestadmin.datasource-sequelize.SequelizeDataSource#sequelize-1)

### Accessors

- [collections](../wiki/@forestadmin.datasource-sequelize.SequelizeDataSource#collections-1)
- [schema](../wiki/@forestadmin.datasource-sequelize.SequelizeDataSource#schema-1)

### Methods

- [addCollection](../wiki/@forestadmin.datasource-sequelize.SequelizeDataSource#addcollection-1)
- [createCollections](../wiki/@forestadmin.datasource-sequelize.SequelizeDataSource#createcollections-1)
- [getCollection](../wiki/@forestadmin.datasource-sequelize.SequelizeDataSource#getcollection-1)
- [renderChart](../wiki/@forestadmin.datasource-sequelize.SequelizeDataSource#renderchart-1)

## Constructors

### constructor

• **new SequelizeDataSource**(`sequelize`, `logger?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `sequelize` | `Sequelize` |
| `logger?` | `Logger` |

#### Overrides

BaseDataSource&lt;SequelizeCollection\&gt;.constructor

#### Defined in

[packages/datasource-sequelize/src/datasource.ts:15](https://github.com/ForestAdmin/agent-nodejs/blob/7c9b8e3/packages/datasource-sequelize/src/datasource.ts#L15)

## Properties

### \_collections

• `Protected` **\_collections**: `Object`

#### Index signature

▪ [collectionName: `string`]: `T`

#### Inherited from

BaseDataSource.\_collections

#### Defined in

packages/datasource-toolkit/dist/src/base-datasource.d.ts:6

___

### sequelize

• `Protected` **sequelize**: `Sequelize` = `null`

We can't directly use the Sequelize version we install in the package.json
as the customer's version may be different.
To ensure compatibility, we need to only import types from Sequelize,
   and use the customer sequelize version to deal with the data manipulation.

#### Defined in

[packages/datasource-sequelize/src/datasource.ts:13](https://github.com/ForestAdmin/agent-nodejs/blob/7c9b8e3/packages/datasource-sequelize/src/datasource.ts#L13)

## Accessors

### collections

• `get` **collections**(): `T`[]

#### Returns

`T`[]

#### Inherited from

BaseDataSource.collections

#### Defined in

packages/datasource-toolkit/dist/src/base-datasource.d.ts:9

___

### schema

• `get` **schema**(): `DataSourceSchema`

#### Returns

`DataSourceSchema`

#### Inherited from

BaseDataSource.schema

#### Defined in

packages/datasource-toolkit/dist/src/base-datasource.d.ts:10

## Methods

### addCollection

▸ **addCollection**(`collection`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`SequelizeCollection`](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection) |

#### Returns

`void`

#### Inherited from

BaseDataSource.addCollection

#### Defined in

packages/datasource-toolkit/dist/src/base-datasource.d.ts:12

___

### createCollections

▸ `Protected` **createCollections**(`models`, `logger?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `models` | `Object` |
| `logger?` | `Logger` |

#### Returns

`void`

#### Defined in

[packages/datasource-sequelize/src/datasource.ts:25](https://github.com/ForestAdmin/agent-nodejs/blob/7c9b8e3/packages/datasource-sequelize/src/datasource.ts#L25)

___

### getCollection

▸ **getCollection**(`name`): [`SequelizeCollection`](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

[`SequelizeCollection`](../wiki/@forestadmin.datasource-sequelize.SequelizeCollection)

#### Inherited from

BaseDataSource.getCollection

#### Defined in

packages/datasource-toolkit/dist/src/base-datasource.d.ts:11

___

### renderChart

▸ **renderChart**(`caller`, `name`): `Promise`<`unknown`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | `Caller` |
| `name` | `string` |

#### Returns

`Promise`<`unknown`\>

#### Inherited from

BaseDataSource.renderChart

#### Defined in

packages/datasource-toolkit/dist/src/base-datasource.d.ts:13
