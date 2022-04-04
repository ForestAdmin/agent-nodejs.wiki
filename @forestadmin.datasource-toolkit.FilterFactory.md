# Class: FilterFactory

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).FilterFactory

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.FilterFactory#constructor)

### Methods

- [getPreviousPeriodFilter](../wiki/@forestadmin.datasource-toolkit.FilterFactory#getpreviousperiodfilter)
- [makeForeignFilter](../wiki/@forestadmin.datasource-toolkit.FilterFactory#makeforeignfilter)
- [makeThroughFilter](../wiki/@forestadmin.datasource-toolkit.FilterFactory#makethroughfilter)

## Constructors

### constructor

• **new FilterFactory**()

## Methods

### getPreviousPeriodFilter

▸ `Static` **getPreviousPeriodFilter**(`filter`): [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |

#### Returns

[`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/factory.ts:41](https://github.com/ForestAdmin/agent-nodejs/blob/77b7a3a/packages/datasource-toolkit/src/interfaces/query/filter/factory.ts#L41)

___

### makeForeignFilter

▸ `Static` **makeForeignFilter**(`collection`, `id`, `relationName`, `baseForeignFilter`): `Promise`<[`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)\>

Given a collection and a OneToMany/ManyToMany relation, generate a filter which
- match only children of the provided recordId
- can apply on the target collection of the relation

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `id` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid) |
| `relationName` | `string` |
| `baseForeignFilter` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |

#### Returns

`Promise`<[`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/factory.ts:144](https://github.com/ForestAdmin/agent-nodejs/blob/77b7a3a/packages/datasource-toolkit/src/interfaces/query/filter/factory.ts#L144)

___

### makeThroughFilter

▸ `Static` **makeThroughFilter**(`collection`, `id`, `relationName`, `baseForeignFilter`): `Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

Make a filter targeting the through collection of a many to many relationship from the relation
and a filter to the target collection.

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `id` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid) |
| `relationName` | `string` |
| `baseForeignFilter` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |

#### Returns

`Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/factory.ts:95](https://github.com/ForestAdmin/agent-nodejs/blob/77b7a3a/packages/datasource-toolkit/src/interfaces/query/filter/factory.ts#L95)
