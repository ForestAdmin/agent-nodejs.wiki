# Class: DataSourceDecorator<CollectionDecorator\>

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).DataSourceDecorator

## Type parameters

| Name | Type |
| :------ | :------ |
| `CollectionDecorator` | extends [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) = [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |

## Hierarchy

- [`BaseDataSource`](../wiki/@forestadmin.datasource-toolkit.BaseDataSource)<`CollectionDecorator`\>

  ↳ **`DataSourceDecorator`**

  ↳↳ [`ChartDataSourceDecorator`](../wiki/@forestadmin.datasource-toolkit.ChartDataSourceDecorator)

  ↳↳ [`RenameCollectionDataSourceDecorator`](../wiki/@forestadmin.datasource-toolkit.RenameCollectionDataSourceDecorator)

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator#constructor-1)

### Properties

- [\_collections](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator#_collections-1)
- [childDataSource](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator#childdatasource-1)

### Accessors

- [collections](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator#collections-1)
- [schema](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator#schema-1)

### Methods

- [addCollection](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator#addcollection-1)
- [addCollectionObserver](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator#addcollectionobserver-1)
- [getCollection](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator#getcollection-1)
- [renderChart](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator#renderchart-1)

## Constructors

### constructor

• **new DataSourceDecorator**<`CollectionDecorator`\>(`childDataSource`, `CollectionDecoratorCtor`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `CollectionDecorator` | extends [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) = [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `childDataSource` | [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource) |
| `CollectionDecoratorCtor` | `CollectionDecoratorConstructor`<`CollectionDecorator`\> |

#### Overrides

[BaseDataSource](../wiki/@forestadmin.datasource-toolkit.BaseDataSource).[constructor](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#constructor-1)

#### Defined in

[packages/datasource-toolkit/src/decorators/datasource-decorator.ts:27](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/datasource-decorator.ts#L27)

## Properties

### \_collections

• `Protected` **\_collections**: `Object` = `{}`

#### Index signature

▪ [collectionName: `string`]: `T`

#### Inherited from

[BaseDataSource](../wiki/@forestadmin.datasource-toolkit.BaseDataSource).[_collections](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#_collections-1)

#### Defined in

[packages/datasource-toolkit/src/base-datasource.ts:7](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/base-datasource.ts#L7)

___

### childDataSource

• `Protected` `Readonly` **childDataSource**: [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource)

#### Defined in

[packages/datasource-toolkit/src/decorators/datasource-decorator.ts:14](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/datasource-decorator.ts#L14)

## Accessors

### collections

• `get` **collections**(): `T`[]

#### Returns

`T`[]

#### Inherited from

BaseDataSource.collections

#### Defined in

[packages/datasource-toolkit/src/base-datasource.ts:9](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/base-datasource.ts#L9)

___

### schema

• `get` **schema**(): [`DataSourceSchema`](../wiki/@forestadmin.datasource-toolkit#datasourceschema-1)

#### Returns

[`DataSourceSchema`](../wiki/@forestadmin.datasource-toolkit#datasourceschema-1)

#### Overrides

BaseDataSource.schema

#### Defined in

[packages/datasource-toolkit/src/decorators/datasource-decorator.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/datasource-decorator.ts#L18)

## Methods

### addCollection

▸ **addCollection**(`collection`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | `CollectionDecorator` |

#### Returns

`void`

#### Inherited from

[BaseDataSource](../wiki/@forestadmin.datasource-toolkit.BaseDataSource).[addCollection](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#addcollection-1)

#### Defined in

[packages/datasource-toolkit/src/base-datasource.ts:25](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/base-datasource.ts#L25)

___

### addCollectionObserver

▸ **addCollectionObserver**(`collection`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/decorators/datasource-decorator.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/datasource-decorator.ts#L22)

___

### getCollection

▸ **getCollection**(`name`): `CollectionDecorator`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`CollectionDecorator`

#### Inherited from

[BaseDataSource](../wiki/@forestadmin.datasource-toolkit.BaseDataSource).[getCollection](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#getcollection-1)

#### Defined in

[packages/datasource-toolkit/src/base-datasource.ts:17](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/base-datasource.ts#L17)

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

#### Overrides

[BaseDataSource](../wiki/@forestadmin.datasource-toolkit.BaseDataSource).[renderChart](../wiki/@forestadmin.datasource-toolkit.BaseDataSource#renderchart-1)

#### Defined in

[packages/datasource-toolkit/src/decorators/datasource-decorator.ts:46](https://github.com/ForestAdmin/agent-nodejs/blob/ac74caf/packages/datasource-toolkit/src/decorators/datasource-decorator.ts#L46)
