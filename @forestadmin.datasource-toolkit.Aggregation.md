# Class: Aggregation

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).Aggregation

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.Aggregation#constructor-1)

### Properties

- [field](../wiki/@forestadmin.datasource-toolkit.Aggregation#field-1)
- [groups](../wiki/@forestadmin.datasource-toolkit.Aggregation#groups-1)
- [operation](../wiki/@forestadmin.datasource-toolkit.Aggregation#operation-1)

### Accessors

- [projection](../wiki/@forestadmin.datasource-toolkit.Aggregation#projection-1)

### Methods

- [apply](../wiki/@forestadmin.datasource-toolkit.Aggregation#apply-1)
- [nest](../wiki/@forestadmin.datasource-toolkit.Aggregation#nest-1)
- [replaceFields](../wiki/@forestadmin.datasource-toolkit.Aggregation#replacefields-1)

## Constructors

### constructor

• **new Aggregation**(`components`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `components` | `GenericAggregation` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:56](https://github.com/ForestAdmin/agent-nodejs/blob/7c9b8e3/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L56)

## Properties

### field

• `Optional` **field**: `string`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:45](https://github.com/ForestAdmin/agent-nodejs/blob/7c9b8e3/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L45)

___

### groups

• `Optional` **groups**: { `field`: `string` ; `operation?`: [`DateOperation`](../wiki/@forestadmin.datasource-toolkit#dateoperation-1)  }[]

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:47](https://github.com/ForestAdmin/agent-nodejs/blob/7c9b8e3/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L47)

___

### operation

• **operation**: [`AggregationOperation`](../wiki/@forestadmin.datasource-toolkit#aggregationoperation-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:46](https://github.com/ForestAdmin/agent-nodejs/blob/7c9b8e3/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L46)

## Accessors

### projection

• `get` **projection**(): [`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Returns

[`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:49](https://github.com/ForestAdmin/agent-nodejs/blob/7c9b8e3/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L49)

## Methods

### apply

▸ **apply**(`records`, `timezone`, `limit?`): [`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `records` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[] |
| `timezone` | `string` |
| `limit?` | `number` |

#### Returns

[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>[]

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:62](https://github.com/ForestAdmin/agent-nodejs/blob/7c9b8e3/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L62)

___

### nest

▸ **nest**(`prefix`): [`Aggregation`](../wiki/@forestadmin.datasource-toolkit.Aggregation)

#### Parameters

| Name | Type |
| :------ | :------ |
| `prefix` | `string` |

#### Returns

[`Aggregation`](../wiki/@forestadmin.datasource-toolkit.Aggregation)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:78](https://github.com/ForestAdmin/agent-nodejs/blob/7c9b8e3/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L78)

___

### replaceFields

▸ **replaceFields**(`handler`): [`Aggregation`](../wiki/@forestadmin.datasource-toolkit.Aggregation)

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | (`field`: `string`) => `string` |

#### Returns

[`Aggregation`](../wiki/@forestadmin.datasource-toolkit.Aggregation)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:99](https://github.com/ForestAdmin/agent-nodejs/blob/7c9b8e3/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L99)
