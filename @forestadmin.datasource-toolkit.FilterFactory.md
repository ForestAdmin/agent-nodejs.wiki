# Class: FilterFactory

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).FilterFactory

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.FilterFactory#constructor-1)

### Methods

- [getPreviousPeriodFilter](../wiki/@forestadmin.datasource-toolkit.FilterFactory#getpreviousperiodfilter-1)
- [makeForeignFilter](../wiki/@forestadmin.datasource-toolkit.FilterFactory#makeforeignfilter-1)
- [makeThroughFilter](../wiki/@forestadmin.datasource-toolkit.FilterFactory#makethroughfilter-1)

## Constructors

### constructor

• **new FilterFactory**()

## Methods

### getPreviousPeriodFilter

▸ `Static` **getPreviousPeriodFilter**(`filter`, `timezone`): [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter` | [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter) |
| `timezone` | `string` |

#### Returns

[`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/factory.ts:42](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/query/filter/factory.ts#L42)

___

### makeForeignFilter

▸ `Static` **makeForeignFilter**(`collection`, `id`, `relationName`, `caller`, `baseForeignFilter`): `Promise`<[`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)\>

Given a collection and a OneToMany/ManyToMany relation, generate a filter which
- match only children of the provided recordId
- can apply on the target collection of the relation

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `id` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid-1) |
| `relationName` | `string` |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `baseForeignFilter` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |

#### Returns

`Promise`<[`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/factory.ts:162](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/query/filter/factory.ts#L162)

___

### makeThroughFilter

▸ `Static` **makeThroughFilter**(`collection`, `id`, `relationName`, `caller`, `baseForeignFilter`): `Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

Make a filter targeting the through collection of a many to many relationship from the relation
and a filter to the target collection.

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `id` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid-1) |
| `relationName` | `string` |
| `caller` | [`Caller`](../wiki/@forestadmin.datasource-toolkit#caller-1) |
| `baseForeignFilter` | [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter) |

#### Returns

`Promise`<[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/factory.ts:98](https://github.com/ForestAdmin/agent-nodejs/blob/89b977f/packages/datasource-toolkit/src/interfaces/query/filter/factory.ts#L98)
