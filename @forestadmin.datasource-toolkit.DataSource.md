# Interface: DataSource

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).DataSource

## Implemented by

- [`BaseDataSource`](../wiki/@forestadmin.datasource-toolkit.BaseDataSource)

## Table of contents

### Accessors

- [collections](../wiki/@forestadmin.datasource-toolkit.DataSource#collections-1)
- [schema](../wiki/@forestadmin.datasource-toolkit.DataSource#schema-1)

### Methods

- [addCollection](../wiki/@forestadmin.datasource-toolkit.DataSource#addcollection-1)
- [getCollection](../wiki/@forestadmin.datasource-toolkit.DataSource#getcollection-1)
- [renderChart](../wiki/@forestadmin.datasource-toolkit.DataSource#renderchart-1)

## Accessors

### collections

• `get` **collections**(): [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection)[]

#### Returns

[`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection)[]

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-toolkit/src/interfaces/collection.ts#L12)

___

### schema

• `get` **schema**(): [`DataSourceSchema`](../wiki/@forestadmin.datasource-toolkit#datasourceschema-1)

#### Returns

[`DataSourceSchema`](../wiki/@forestadmin.datasource-toolkit#datasourceschema-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:13](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-toolkit/src/interfaces/collection.ts#L13)

## Methods

### addCollection

▸ **addCollection**(`collection`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:16](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-toolkit/src/interfaces/collection.ts#L16)

___

### getCollection

▸ **getCollection**(`name`): [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

[`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection)

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:15](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-toolkit/src/interfaces/collection.ts#L15)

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

#### Defined in

[packages/datasource-toolkit/src/interfaces/collection.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-toolkit/src/interfaces/collection.ts#L18)
