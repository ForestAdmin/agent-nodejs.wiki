# Class: Filter

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).Filter

## Hierarchy

- **`Filter`**

  ↳ [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.Filter#constructor-1)

### Properties

- [conditionTree](../wiki/@forestadmin.datasource-toolkit.Filter#conditiontree-1)
- [search](../wiki/@forestadmin.datasource-toolkit.Filter#search-1)
- [searchExtended](../wiki/@forestadmin.datasource-toolkit.Filter#searchextended-1)
- [segment](../wiki/@forestadmin.datasource-toolkit.Filter#segment-1)

### Accessors

- [isNestable](../wiki/@forestadmin.datasource-toolkit.Filter#isnestable-1)

### Methods

- [nest](../wiki/@forestadmin.datasource-toolkit.Filter#nest-1)
- [override](../wiki/@forestadmin.datasource-toolkit.Filter#override-1)

## Constructors

### constructor

• **new Filter**(`parts`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `parts` | [`FilterComponents`](../wiki/@forestadmin.datasource-toolkit#filtercomponents-1) |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:31](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L31)

## Properties

### conditionTree

• `Optional` **conditionTree**: [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L22)

___

### search

• `Optional` **search**: `string`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L23)

___

### searchExtended

• `Optional` **searchExtended**: `boolean`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L24)

___

### segment

• `Optional` **segment**: `string`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:25](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L25)

## Accessors

### isNestable

• `get` **isNestable**(): `boolean`

#### Returns

`boolean`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:27](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L27)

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

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:42](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L42)

___

### override

▸ **override**(`fields`): [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

#### Parameters

| Name | Type |
| :------ | :------ |
| `fields` | [`FilterComponents`](../wiki/@forestadmin.datasource-toolkit#filtercomponents-1) |

#### Returns

[`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:38](https://github.com/ForestAdmin/agent-nodejs/blob/e6696fc/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L38)
