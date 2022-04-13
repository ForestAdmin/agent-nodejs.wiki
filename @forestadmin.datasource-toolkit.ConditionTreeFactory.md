# Class: ConditionTreeFactory

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).ConditionTreeFactory

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#constructor)

### Properties

- [MatchAll](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#matchall)
- [MatchNone](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#matchnone)

### Methods

- [fromPlainObject](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#fromplainobject)
- [intersect](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#intersect)
- [matchIds](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#matchids)
- [matchRecords](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#matchrecords)
- [union](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory#union)

## Constructors

### constructor

• **new ConditionTreeFactory**()

## Properties

### MatchAll

▪ `Static` **MatchAll**: [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree) = `null`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L12)

___

### MatchNone

▪ `Static` **MatchNone**: [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:11](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L11)

## Methods

### fromPlainObject

▸ `Static` **fromPlainObject**(`json`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `json` | `PlainConditionTree` |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:52](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L52)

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

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:42](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L42)

___

### matchIds

▸ `Static` **matchIds**(`schema`, `ids`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema) |
| `ids` | [`CompositeId`](../wiki/@forestadmin.datasource-toolkit#compositeid)[] |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:20](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L20)

___

### matchRecords

▸ `Static` **matchRecords**(`schema`, `records`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema) |
| `records` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata)[] |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:14](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L14)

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

[packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts:38](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/interfaces/query/condition-tree/factory.ts#L38)
