# Class: ConditionTree

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).ConditionTree

## Hierarchy

- **`ConditionTree`**

  ↳ [`ConditionTreeBranch`](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch)

  ↳ [`ConditionTreeLeaf`](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf)

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.ConditionTree#constructor-1)

### Accessors

- [projection](../wiki/@forestadmin.datasource-toolkit.ConditionTree#projection-1)

### Methods

- [apply](../wiki/@forestadmin.datasource-toolkit.ConditionTree#apply-1)
- [everyLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTree#everyleaf-1)
- [forEachLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTree#foreachleaf-1)
- [inverse](../wiki/@forestadmin.datasource-toolkit.ConditionTree#inverse-1)
- [match](../wiki/@forestadmin.datasource-toolkit.ConditionTree#match-1)
- [nest](../wiki/@forestadmin.datasource-toolkit.ConditionTree#nest-1)
- [replaceFields](../wiki/@forestadmin.datasource-toolkit.ConditionTree#replacefields-1)
- [replaceLeafs](../wiki/@forestadmin.datasource-toolkit.ConditionTree#replaceleafs-1)
- [replaceLeafsAsync](../wiki/@forestadmin.datasource-toolkit.ConditionTree#replaceleafsasync-1)
- [someLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTree#someleaf-1)
- [unnest](../wiki/@forestadmin.datasource-toolkit.ConditionTree#unnest-1)

## Constructors

### constructor

• **new ConditionTree**()

## Accessors

### projection

• `Abstract` `get` **projection**(): [`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Returns

[`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:30](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L30)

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

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:32](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L32)

___

### everyLeaf

▸ `Abstract` **everyLeaf**(`handler`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`LeafTester`](../wiki/@forestadmin.datasource-toolkit#leaftester-1) |

#### Returns

`boolean`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:27](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L27)

___

### forEachLeaf

▸ `Abstract` **forEachLeaf**(`handler`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`LeafCallback`](../wiki/@forestadmin.datasource-toolkit#leafcallback-1) |

#### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:26](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L26)

___

### inverse

▸ `Abstract` **inverse**(): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:20](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L20)

___

### match

▸ `Abstract` **match**(`record`, `collection`, `timezone`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `record` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) |
| `collection` | [`Collection`](../wiki/@forestadmin.datasource-toolkit.Collection) |
| `timezone` | `string` |

#### Returns

`boolean`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L24)

___

### nest

▸ **nest**(`prefix`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `prefix` | `string` |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:36](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L36)

___

### replaceFields

▸ **replaceFields**(`handler`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | (`field`: `string`) => `string` |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:59](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L59)

___

### replaceLeafs

▸ `Abstract` **replaceLeafs**(`handler`, `bind?`): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`LeafReplacer`](../wiki/@forestadmin.datasource-toolkit#leafreplacer-1) |
| `bind?` | `unknown` |

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:21](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L21)

___

### replaceLeafsAsync

▸ `Abstract` **replaceLeafsAsync**(`handler`, `bind?`): `Promise`<[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`AsyncLeafReplacer`](../wiki/@forestadmin.datasource-toolkit#asyncleafreplacer-1) |
| `bind?` | `unknown` |

#### Returns

`Promise`<[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L22)

___

### someLeaf

▸ `Abstract` **someLeaf**(`handler`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`LeafTester`](../wiki/@forestadmin.datasource-toolkit#leaftester-1) |

#### Returns

`boolean`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:28](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L28)

___

### unnest

▸ **unnest**(): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:42](https://github.com/ForestAdmin/agent-nodejs/blob/c617f02/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L42)
