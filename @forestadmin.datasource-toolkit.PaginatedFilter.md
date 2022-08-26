# Class: PaginatedFilter

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).PaginatedFilter

## Hierarchy

- [`Filter`](../wiki/@forestadmin.datasource-toolkit.Filter)

  ↳ **`PaginatedFilter`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#constructor-1)

### Properties

- [conditionTree](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#conditiontree-1)
- [page](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#page-1)
- [search](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#search-1)
- [searchExtended](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#searchextended-1)
- [segment](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#segment-1)
- [sort](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#sort-1)

### Accessors

- [isNestable](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#isnestable-1)

### Methods

- [nest](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#nest-1)
- [override](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter#override-1)

## Constructors

### constructor

• **new PaginatedFilter**(`parts`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `parts` | [`PaginatedFilterComponents`](../wiki/@forestadmin.datasource-toolkit#paginatedfiltercomponents-1) |

#### Overrides

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[constructor](../wiki/@forestadmin.datasource-toolkit.Filter#constructor-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/36b0783/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L23)

## Properties

### conditionTree

• `Optional` **conditionTree**: [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Inherited from

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[conditionTree](../wiki/@forestadmin.datasource-toolkit.Filter#conditiontree-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/36b0783/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L22)

___

### page

• `Optional` **page**: [`Page`](../wiki/@forestadmin.datasource-toolkit.Page)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:21](https://github.com/ForestAdmin/agent-nodejs/blob/36b0783/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L21)

___

### search

• `Optional` **search**: `string`

#### Inherited from

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[search](../wiki/@forestadmin.datasource-toolkit.Filter#search-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/36b0783/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L23)

___

### searchExtended

• `Optional` **searchExtended**: `boolean`

#### Inherited from

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[searchExtended](../wiki/@forestadmin.datasource-toolkit.Filter#searchextended-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/36b0783/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L24)

___

### segment

• `Optional` **segment**: `string`

#### Inherited from

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[segment](../wiki/@forestadmin.datasource-toolkit.Filter#segment-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:25](https://github.com/ForestAdmin/agent-nodejs/blob/36b0783/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L25)

___

### sort

• `Optional` **sort**: [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:20](https://github.com/ForestAdmin/agent-nodejs/blob/36b0783/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L20)

## Accessors

### isNestable

• `get` **isNestable**(): `boolean`

#### Returns

`boolean`

#### Inherited from

Filter.isNestable

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:27](https://github.com/ForestAdmin/agent-nodejs/blob/36b0783/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L27)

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

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[nest](../wiki/@forestadmin.datasource-toolkit.Filter#nest-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:33](https://github.com/ForestAdmin/agent-nodejs/blob/36b0783/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L33)

___

### override

▸ **override**(`fields`): [`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)

#### Parameters

| Name | Type |
| :------ | :------ |
| `fields` | [`PaginatedFilterComponents`](../wiki/@forestadmin.datasource-toolkit#paginatedfiltercomponents-1) |

#### Returns

[`PaginatedFilter`](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)

#### Overrides

[Filter](../wiki/@forestadmin.datasource-toolkit.Filter).[override](../wiki/@forestadmin.datasource-toolkit.Filter#override-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:29](https://github.com/ForestAdmin/agent-nodejs/blob/36b0783/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L29)
