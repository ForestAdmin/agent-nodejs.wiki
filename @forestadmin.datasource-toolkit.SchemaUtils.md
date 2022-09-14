# Class: SchemaUtils

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).SchemaUtils

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.SchemaUtils#constructor-1)

### Methods

- [getPrimaryKeys](../wiki/@forestadmin.datasource-toolkit.SchemaUtils#getprimarykeys-1)
- [getToManyRelation](../wiki/@forestadmin.datasource-toolkit.SchemaUtils#gettomanyrelation-1)
- [isForeignKey](../wiki/@forestadmin.datasource-toolkit.SchemaUtils#isforeignkey-1)

## Constructors

### constructor

• **new SchemaUtils**()

## Methods

### getPrimaryKeys

▸ `Static` **getPrimaryKeys**(`schema`): `string`[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1) |

#### Returns

`string`[]

#### Defined in

[packages/datasource-toolkit/src/utils/schema.ts:4](https://github.com/ForestAdmin/agent-nodejs/blob/39d6ac7/packages/datasource-toolkit/src/utils/schema.ts#L4)

___

### getToManyRelation

▸ `Static` **getToManyRelation**(`schema`, `relationName`): [`OneToManySchema`](../wiki/@forestadmin.datasource-toolkit#onetomanyschema-1) \| [`ManyToManySchema`](../wiki/@forestadmin.datasource-toolkit#manytomanyschema-1)

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1) |
| `relationName` | `string` |

#### Returns

[`OneToManySchema`](../wiki/@forestadmin.datasource-toolkit#onetomanyschema-1) \| [`ManyToManySchema`](../wiki/@forestadmin.datasource-toolkit#manytomanyschema-1)

#### Defined in

[packages/datasource-toolkit/src/utils/schema.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/39d6ac7/packages/datasource-toolkit/src/utils/schema.ts#L23)

___

### isForeignKey

▸ `Static` **isForeignKey**(`schema`, `name`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1) |
| `name` | `string` |

#### Returns

`boolean`

#### Defined in

[packages/datasource-toolkit/src/utils/schema.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/39d6ac7/packages/datasource-toolkit/src/utils/schema.ts#L12)
