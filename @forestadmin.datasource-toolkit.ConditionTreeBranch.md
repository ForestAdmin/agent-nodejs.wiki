# Class: ConditionTreeBranch

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).ConditionTreeBranch

## Hierarchy

- [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

  ↳ **`ConditionTreeBranch`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#constructor-1)

### Properties

- [aggregator](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#aggregator-1)
- [conditions](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#conditions-1)

### Accessors

- [projection](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#projection-1)

### Methods

- [apply](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#apply-1)
- [everyLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#everyleaf-1)
- [forEachLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#foreachleaf-1)
- [inverse](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#inverse-1)
- [match](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#match-1)
- [nest](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#nest-1)
- [replaceFields](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#replacefields-1)
- [replaceLeafs](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#replaceleafs-1)
- [replaceLeafsAsync](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#replaceleafsasync-1)
- [someLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#someleaf-1)
- [unnest](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch#unnest-1)

## Constructors

### constructor

• **new ConditionTreeBranch**(`aggregator`, `conditions`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregator` | [`Aggregator`](../wiki/@forestadmin.datasource-toolkit#aggregator-2) |
| `conditions` | [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)[] |

#### Overrides

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[constructor](../wiki/@forestadmin.datasource-toolkit.ConditionTree#constructor-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:35](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L35)

## Properties

### aggregator

• **aggregator**: [`Aggregator`](../wiki/@forestadmin.datasource-toolkit#aggregator-2)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:25](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L25)

___

### conditions

• **conditions**: [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)[]

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:26](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L26)

## Accessors

### projection

• `get` **projection**(): [`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Returns

[`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Overrides

ConditionTree.projection

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:28](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L28)

## Methods

### apply

▸ **apply**(`records`, `collection`, `timezone`): [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `records` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[] |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `timezone` | `string` |

#### Returns

[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]

#### Inherited from

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[apply](../wiki/@forestadmin.datasource-toolkit.ConditionTree#apply-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:32](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L32)

___

### everyLeaf

▸ **everyLeaf**(`handler`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`LeafTester`](../wiki/@forestadmin.datasource-toolkit#leaftester-1) |

#### Returns

`boolean`

#### Overrides

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[everyLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTree#everyleaf-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:45](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L45)

___

### forEachLeaf

▸ **forEachLeaf**(`handler`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`LeafCallback`](../wiki/@forestadmin.datasource-toolkit#leafcallback-1) |

#### Returns

`void`

#### Overrides

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[forEachLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTree#foreachleaf-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:41](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L41)

___

### inverse

▸ **inverse**(): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Overrides

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[inverse](../wiki/@forestadmin.datasource-toolkit.ConditionTree#inverse-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:53](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L53)

___

### match

▸ **match**(`record`, `collection`, `timezone`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `record` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `timezone` | `string` |

#### Returns

`boolean`

#### Overrides

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[match](../wiki/@forestadmin.datasource-toolkit.ConditionTree#match-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:76](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L76)

___

### nest

▸ **nest**(`prefix`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `prefix` | `string` |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Inherited from

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[nest](../wiki/@forestadmin.datasource-toolkit.ConditionTree#nest-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:36](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L36)

___

### replaceFields

▸ **replaceFields**(`handler`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | (`field`: `string`) => `string` |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Inherited from

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[replaceFields](../wiki/@forestadmin.datasource-toolkit.ConditionTree#replacefields-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:59](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L59)

___

### replaceLeafs

▸ **replaceLeafs**(`handler`, `bind?`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`LeafReplacer`](../wiki/@forestadmin.datasource-toolkit#leafreplacer-1) |
| `bind?` | `unknown` |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Overrides

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[replaceLeafs](../wiki/@forestadmin.datasource-toolkit.ConditionTree#replaceleafs-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:62](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L62)

___

### replaceLeafsAsync

▸ **replaceLeafsAsync**(`handler`, `bind?`): `Promise`<[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`AsyncLeafReplacer`](../wiki/@forestadmin.datasource-toolkit#asyncleafreplacer-1) |
| `bind?` | `unknown` |

#### Returns

`Promise`<[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)\>

#### Overrides

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[replaceLeafsAsync](../wiki/@forestadmin.datasource-toolkit.ConditionTree#replaceleafsasync-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:69](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L69)

___

### someLeaf

▸ **someLeaf**(`handler`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`LeafTester`](../wiki/@forestadmin.datasource-toolkit#leaftester-1) |

#### Returns

`boolean`

#### Overrides

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[someLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTree#someleaf-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:49](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L49)

___

### unnest

▸ **unnest**(): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Inherited from

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[unnest](../wiki/@forestadmin.datasource-toolkit.ConditionTree#unnest-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:42](https://github.com/ForestAdmin/agent-nodejs/blob/c03e342/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L42)
