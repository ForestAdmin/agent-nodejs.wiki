# Class: Filter

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).Filter

## Hierarchy

- **`Filter`**

  ↳ [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.Filter#constructor)

### Properties

- [conditionTree](../wiki/@forestadmin.datasource-toolkit.Filter#conditiontree)
- [search](../wiki/@forestadmin.datasource-toolkit.Filter#search)
- [searchExtended](../wiki/@forestadmin.datasource-toolkit.Filter#searchextended)
- [segment](../wiki/@forestadmin.datasource-toolkit.Filter#segment)
- [timezone](../wiki/@forestadmin.datasource-toolkit.Filter#timezone)

### Accessors

- [isNestable](../wiki/@forestadmin.datasource-toolkit.Filter#isnestable)

### Methods

- [nest](../wiki/@forestadmin.datasource-toolkit.Filter#nest)
- [override](../wiki/@forestadmin.datasource-toolkit.Filter#override)

## Constructors

### constructor

• **new Filter**(`parts`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `parts` | [`FilterComponents`](../wiki/@forestadmin.datasource-toolkit#filtercomponents) |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:30](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L30)

## Properties

### conditionTree

• `Optional` **conditionTree**: [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:20](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L20)

___

### search

• `Optional` **search**: `string`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:21](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L21)

___

### searchExtended

• `Optional` **searchExtended**: `boolean`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L22)

___

### segment

• `Optional` **segment**: `string`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L23)

___

### timezone

• `Optional` **timezone**: `string`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L24)

## Accessors

### isNestable

• `get` **isNestable**(): `boolean`

#### Returns

`boolean`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:26](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L26)

## Methods

### nest

▸ **nest**(`prefix`): [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

#### Parameters

| Name | Type |
| :------ | :------ |
| `prefix` | `string` |

#### Returns

[`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:42](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L42)

___

### override

▸ **override**(`fields`): [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

#### Parameters

| Name | Type |
| :------ | :------ |
| `fields` | [`FilterComponents`](../wiki/@forestadmin.datasource-toolkit#filtercomponents) |

#### Returns

[`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:38](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L38)
