# Class: ConditionTreeFactory

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).ConditionTreeFactory

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#constructor-1)

### Properties

- [MatchAll](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#matchall-1)
- [MatchNone](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#matchnone-1)

### Methods

- [fromPlainObject](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#fromplainobject-1)
- [intersect](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#intersect-1)
- [matchIds](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#matchids-1)
- [matchRecords](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#matchrecords-1)
- [union](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#union-1)

## Constructors

### constructor

• **new ConditionTreeFactory**()

## Properties

### MatchAll

▪ `Static` **MatchAll**: [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree) = `null`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:16](https://github.com/ForestAdmin/agent-nodejs/blob/39d6ac7/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L16)

___

### MatchNone

▪ `Static` **MatchNone**: [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:15](https://github.com/ForestAdmin/agent-nodejs/blob/39d6ac7/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L15)

## Methods

### fromPlainObject

▸ `Static` **fromPlainObject**(`json`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `json` | `GenericTree` |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:56](https://github.com/ForestAdmin/agent-nodejs/blob/39d6ac7/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L56)

___

### intersect

▸ `Static` **intersect**(...`trees`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...trees` | [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)[] |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:46](https://github.com/ForestAdmin/agent-nodejs/blob/39d6ac7/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L46)

___

### matchIds

▸ `Static` **matchIds**(`schema`, `ids`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1) |
| `ids` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid-1)[] |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/39d6ac7/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L24)

___

### matchRecords

▸ `Static` **matchRecords**(`schema`, `records`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema-1) |
| `records` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[] |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/39d6ac7/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L18)

___

### union

▸ `Static` **union**(...`trees`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...trees` | [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)[] |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:42](https://github.com/ForestAdmin/agent-nodejs/blob/39d6ac7/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L42)
