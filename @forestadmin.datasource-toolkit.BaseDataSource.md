# Class: BaseDataSource<T\>

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).BaseDataSource

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) = [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |

## Hierarchy

- **`BaseDataSource`**

  ↳ [`CompositeDatasource`](../wiki/@forestadmin.datasource-toolkit.CompositeDatasource)

  ↳ [`DataSourceDecorator`](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator)

## Implements

- [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource)

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#constructor-1)

### Properties

- [\_collections](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#_collections-1)

### Accessors

- [collections](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#collections-1)
- [schema](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#schema-1)

### Methods

- [addCollection](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#addcollection-1)
- [getCollection](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#getcollection-1)
- [renderChart](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#renderchart-1)

## Constructors

### constructor

• **new BaseDataSource**<`T`\>()

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) = [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |

## Properties

### \_collections

• `Protected` **\_collections**: `Object` = `{}`

#### Index signature

▪ [collectionName: `string`]: `T`

#### Defined in

[packages/datasource-toolkit/src/base-datasource.ts:7](https://github.com/ForestAdmin/agent-nodejs/blob/8bc6fb3/packages/datasource-toolkit/src/base-datasource.ts#L7)

## Accessors

### collections

• `get` **collections**(): `T`[]

#### Returns

`T`[]

#### Implementation of

DataSource.collections

#### Defined in

[packages/datasource-toolkit/src/base-datasource.ts:9](https://github.com/ForestAdmin/agent-nodejs/blob/8bc6fb3/packages/datasource-toolkit/src/base-datasource.ts#L9)

___

### schema

• `get` **schema**(): [`DataSourceSchema`](../wiki/@forestadmin.datasource-toolkit#datasourceschema-1)

#### Returns

[`DataSourceSchema`](../wiki/@forestadmin.datasource-toolkit#datasourceschema-1)

#### Implementation of

DataSource.schema

#### Defined in

[packages/datasource-toolkit/src/base-datasource.ts:13](https://github.com/ForestAdmin/agent-nodejs/blob/8bc6fb3/packages/datasource-toolkit/src/base-datasource.ts#L13)

## Methods

### addCollection

▸ **addCollection**(`collection`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | `T` |

#### Returns

`void`

#### Implementation of

[DataSource](../wiki/@forestadmin.datasource-toolkit.DataSource).[addCollection](../wiki/@forestadmin.datasource-toolkit.DataSource#addcollection-1)

#### Defined in

[packages/datasource-toolkit/src/base-datasource.ts:25](https://github.com/ForestAdmin/agent-nodejs/blob/8bc6fb3/packages/datasource-toolkit/src/base-datasource.ts#L25)

___

### getCollection

▸ **getCollection**(`name`): `T`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`T`

#### Implementation of

[DataSource](../wiki/@forestadmin.datasource-toolkit.DataSource).[getCollection](../wiki/@forestadmin.datasource-toolkit.DataSource#getcollection-1)

#### Defined in

[packages/datasource-toolkit/src/base-datasource.ts:17](https://github.com/ForestAdmin/agent-nodejs/blob/8bc6fb3/packages/datasource-toolkit/src/base-datasource.ts#L17)

___

### renderChart

▸ **renderChart**(`caller`, `name`): `Promise`<`unknown`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `name` | `string` |

#### Returns

`Promise`<`unknown`\>

#### Implementation of

[DataSource](../wiki/@forestadmin.datasource-toolkit.DataSource).[renderChart](../wiki/@forestadmin.datasource-toolkit.DataSource#renderchart-1)

#### Defined in

[packages/datasource-toolkit/src/base-datasource.ts:32](https://github.com/ForestAdmin/agent-nodejs/blob/8bc6fb3/packages/datasource-toolkit/src/base-datasource.ts#L32)
