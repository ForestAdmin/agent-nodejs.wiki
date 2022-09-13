# Class: ConditionTreeLeaf

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).ConditionTreeLeaf

## Hierarchy

- [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

  ↳ **`ConditionTreeLeaf`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#constructor-1)

### Properties

- [field](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#field-1)
- [operator](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#operator-1)
- [value](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#value-1)

### Accessors

- [projection](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#projection-1)
- [useIntervalOperator](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#useintervaloperator-1)

### Methods

- [apply](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#apply-1)
- [everyLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#everyleaf-1)
- [forEachLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#foreachleaf-1)
- [inverse](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#inverse-1)
- [match](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#match-1)
- [nest](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#nest-1)
- [override](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#override-1)
- [replaceFields](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#replacefields-1)
- [replaceLeafs](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#replaceleafs-1)
- [replaceLeafsAsync](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#replaceleafsasync-1)
- [someLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#someleaf-1)
- [unnest](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf#unnest-1)

## Constructors

### constructor

• **new ConditionTreeLeaf**(`field`, `operator`, `value?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `field` | `string` |
| `operator` | ``"After"`` \| ``"Before"`` \| ``"Equal"`` \| ``"NotEqual"`` \| ``"LessThan"`` \| ``"GreaterThan"`` \| ``"Like"`` \| ``"ILike"`` \| ``"NotContains"`` \| ``"LongerThan"`` \| ``"ShorterThan"`` \| ``"IncludesAll"`` \| ``"Today"`` \| ``"Yesterday"`` \| ``"PreviousMonth"`` \| ``"PreviousQuarter"`` \| ``"PreviousWeek"`` \| ``"PreviousYear"`` \| ``"PreviousMonthToDate"`` \| ``"PreviousQuarterToDate"`` \| ``"PreviousWeekToDate"`` \| ``"PreviousXDaysToDate"`` \| ``"PreviousXDays"`` \| ``"PreviousYearToDate"`` \| ``"Present"`` \| ``"Blank"`` \| ``"Missing"`` \| ``"In"`` \| ``"NotIn"`` \| ``"StartsWith"`` \| ``"EndsWith"`` \| ``"Contains"`` \| ``"IStartsWith"`` \| ``"IEndsWith"`` \| ``"IContains"`` \| ``"AfterXHoursAgo"`` \| ``"BeforeXHoursAgo"`` \| ``"Future"`` \| ``"Past"`` |
| `value?` | `unknown` |

#### Overrides

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[constructor](../wiki/@forestadmin.datasource-toolkit.ConditionTree#constructor-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:41](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L41)

## Properties

### field

• **field**: `string`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:29](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L29)

___

### operator

• **operator**: ``"After"`` \| ``"Before"`` \| ``"Equal"`` \| ``"NotEqual"`` \| ``"LessThan"`` \| ``"GreaterThan"`` \| ``"Like"`` \| ``"ILike"`` \| ``"NotContains"`` \| ``"LongerThan"`` \| ``"ShorterThan"`` \| ``"IncludesAll"`` \| ``"Today"`` \| ``"Yesterday"`` \| ``"PreviousMonth"`` \| ``"PreviousQuarter"`` \| ``"PreviousWeek"`` \| ``"PreviousYear"`` \| ``"PreviousMonthToDate"`` \| ``"PreviousQuarterToDate"`` \| ``"PreviousWeekToDate"`` \| ``"PreviousXDaysToDate"`` \| ``"PreviousXDays"`` \| ``"PreviousYearToDate"`` \| ``"Present"`` \| ``"Blank"`` \| ``"Missing"`` \| ``"In"`` \| ``"NotIn"`` \| ``"StartsWith"`` \| ``"EndsWith"`` \| ``"Contains"`` \| ``"IStartsWith"`` \| ``"IEndsWith"`` \| ``"IContains"`` \| ``"AfterXHoursAgo"`` \| ``"BeforeXHoursAgo"`` \| ``"Future"`` \| ``"Past"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:30](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L30)

___

### value

• `Optional` **value**: `unknown`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:31](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L31)

## Accessors

### projection

• `get` **projection**(): [`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Returns

[`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Overrides

ConditionTree.projection

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:33](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L33)

___

### useIntervalOperator

• `get` **useIntervalOperator**(): `boolean`

#### Returns

`boolean`

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:37](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L37)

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

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:32](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L32)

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

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:52](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L52)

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

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:48](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L48)

___

### inverse

▸ **inverse**(): [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Returns

[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)

#### Overrides

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[inverse](../wiki/@forestadmin.datasource-toolkit.ConditionTree#inverse-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:60](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L60)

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

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:91](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L91)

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

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:36](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L36)

___

### override

▸ **override**(`params`): [`ConditionTreeLeaf`](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf)

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | `Partial`<[`PlainConditionTreeLeaf`](../wiki/@forestadmin.datasource-toolkit#plainconditiontreeleaf-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>\> |

#### Returns

[`ConditionTreeLeaf`](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:127](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L127)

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

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:59](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L59)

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

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:79](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L79)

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

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:85](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L85)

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

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:56](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L56)

___

### unnest

▸ **unnest**(): [`ConditionTreeLeaf`](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf)

#### Returns

[`ConditionTreeLeaf`](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf)

#### Overrides

[ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree).[unnest](../wiki/@forestadmin.datasource-toolkit.ConditionTree#unnest-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:131](https://github.com/ForestAdmin/agent-nodejs/blob/ad2a760/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L131)
