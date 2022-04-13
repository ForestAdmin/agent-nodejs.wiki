# Class: Aggregation

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).Aggregation

## Implements

- [`PlainAggregation`](../wiki/@forestadmin.datasource-toolkit.PlainAggregation)

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.Aggregation#constructor)

### Properties

- [field](../wiki/@forestadmin.datasource-toolkit.Aggregation#field)
- [groups](../wiki/@forestadmin.datasource-toolkit.Aggregation#groups)
- [operation](../wiki/@forestadmin.datasource-toolkit.Aggregation#operation)

### Accessors

- [projection](../wiki/@forestadmin.datasource-toolkit.Aggregation#projection)

### Methods

- [apply](../wiki/@forestadmin.datasource-toolkit.Aggregation#apply)
- [nest](../wiki/@forestadmin.datasource-toolkit.Aggregation#nest)
- [replaceFields](../wiki/@forestadmin.datasource-toolkit.Aggregation#replacefields)

## Constructors

### constructor

• **new Aggregation**(`components`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `components` | [`PlainAggregation`](../wiki/@forestadmin.datasource-toolkit.PlainAggregation) |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:48](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L48)

## Properties

### field

• `Optional` **field**: `string`

#### Implementation of

[PlainAggregation](../wiki/@forestadmin.datasource-toolkit.PlainAggregation).[field](../wiki/@forestadmin.datasource-toolkit.PlainAggregation#field)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:37](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L37)

___

### groups

• `Optional` **groups**: [`AggregationGroup`](../wiki/@forestadmin.datasource-toolkit.AggregationGroup)[]

#### Implementation of

[PlainAggregation](../wiki/@forestadmin.datasource-toolkit.PlainAggregation).[groups](../wiki/@forestadmin.datasource-toolkit.PlainAggregation#groups)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:39](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L39)

___

### operation

• **operation**: [`AggregationOperation`](../wiki/@forestadmin.datasource-toolkit#aggregationoperation)

#### Implementation of

[PlainAggregation](../wiki/@forestadmin.datasource-toolkit.PlainAggregation).[operation](../wiki/@forestadmin.datasource-toolkit.PlainAggregation#operation)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:38](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L38)

## Accessors

### projection

• `get` **projection**(): [`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Returns

[`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:41](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L41)

## Methods

### apply

▸ **apply**(`records`, `timezone`): [`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult)[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `records` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata)[] |
| `timezone` | `string` |

#### Returns

[`AggregateResult`](../wiki/@forestadmin.datasource-toolkit#aggregateresult)[]

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:54](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L54)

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

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:58](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L58)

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

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:79](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L79)
