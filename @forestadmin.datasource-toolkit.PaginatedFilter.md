# Class: PaginatedFilter

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).PaginatedFilter

## Hierarchy

- [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

  ↳ **`PaginatedFilter`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#constructor)

### Properties

- [conditionTree](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#conditiontree)
- [page](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#page)
- [search](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#search)
- [searchExtended](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#searchextended)
- [segment](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#segment)
- [sort](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#sort)
- [timezone](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#timezone)

### Accessors

- [isNestable](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#isnestable)

### Methods

- [nest](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#nest)
- [override](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#override)

## Constructors

### constructor

• **new PaginatedFilter**(`parts`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `parts` | [`PaginatedFilterComponents`](../wiki/@forestadmin.datasource-toolkit#paginatedfiltercomponents) |

#### Overrides

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[constructor](../wiki/@forestadmin.datasource-toolkit.Filter#constructor)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:19](https://github.com/ForestAdmin/agent-nodejs/blob/63ddba6/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L19)

## Properties

### conditionTree

• `Optional` **conditionTree**: [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Inherited from

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[conditionTree](../wiki/@forestadmin.datasource-toolkit.Filter#conditiontree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:20](https://github.com/ForestAdmin/agent-nodejs/blob/63ddba6/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L20)

___

### page

• `Optional` **page**: [`Page`](../wiki/@forestadmin.datasource-toolkit.Page)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:17](https://github.com/ForestAdmin/agent-nodejs/blob/63ddba6/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L17)

___

### search

• `Optional` **search**: `string`

#### Inherited from

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[search](../wiki/@forestadmin.datasource-toolkit.Filter#search)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:21](https://github.com/ForestAdmin/agent-nodejs/blob/63ddba6/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L21)

___

### searchExtended

• `Optional` **searchExtended**: `boolean`

#### Inherited from

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[searchExtended](../wiki/@forestadmin.datasource-toolkit.Filter#searchextended)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/63ddba6/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L22)

___

### segment

• `Optional` **segment**: `string`

#### Inherited from

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[segment](../wiki/@forestadmin.datasource-toolkit.Filter#segment)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/63ddba6/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L23)

___

### sort

• `Optional` **sort**: [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:16](https://github.com/ForestAdmin/agent-nodejs/blob/63ddba6/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L16)

___

### timezone

• `Optional` **timezone**: `string`

#### Inherited from

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[timezone](../wiki/@forestadmin.datasource-toolkit.Filter#timezone)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/63ddba6/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L24)

## Accessors

### isNestable

• `get` **isNestable**(): `boolean`

#### Returns

`boolean`

#### Inherited from

Filter.isNestable

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:26](https://github.com/ForestAdmin/agent-nodejs/blob/63ddba6/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L26)

## Methods

### nest

▸ **nest**(`prefix`): [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)

#### Parameters

| Name | Type |
| :------ | :------ |
| `prefix` | `string` |

#### Returns

[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)

#### Overrides

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[nest](../wiki/@forestadmin.datasource-toolkit.Filter#nest)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:29](https://github.com/ForestAdmin/agent-nodejs/blob/63ddba6/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L29)

___

### override

▸ **override**(`fields`): [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)

#### Parameters

| Name | Type |
| :------ | :------ |
| `fields` | [`PaginatedFilterComponents`](../wiki/@forestadmin.datasource-toolkit#paginatedfiltercomponents) |

#### Returns

[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)

#### Overrides

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[override](../wiki/@forestadmin.datasource-toolkit.Filter#override)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:25](https://github.com/ForestAdmin/agent-nodejs/blob/63ddba6/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L25)
