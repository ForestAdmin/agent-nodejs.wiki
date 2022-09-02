# Interface: ComputedDefinition<S, N\>

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).ComputedDefinition

## Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

## Table of contents

### Properties

- [columnType](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition#columntype-1)
- [defaultValue](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition#defaultvalue-1)
- [dependencies](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition#dependencies-1)
- [enumValues](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition#enumvalues-1)

### Methods

- [getValues](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition#getvalues-1)

## Properties

### columnType

• `Readonly` **columnType**: [`ColumnType`](../wiki/@forestadmin.datasource-toolkit#columntype-3)

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:9](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/computed/types.ts#L9)

___

### defaultValue

• `Optional` `Readonly` **defaultValue**: `unknown`

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:11](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/computed/types.ts#L11)

___

### dependencies

• `Readonly` **dependencies**: [`TFieldName`](../wiki/@forestadmin.datasource-toolkit#tfieldname-1)<`S`, `N`\>[]

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:10](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/computed/types.ts#L10)

___

### enumValues

• `Optional` `Readonly` **enumValues**: `string`[]

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/computed/types.ts#L12)

## Methods

### getValues

▸ **getValues**(`records`, `context`): `unknown`[] \| `Promise`<`unknown`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `records` | [`TRow`](../wiki/@forestadmin.datasource-toolkit#trow-1)<`S`, `N`\>[] |
| `context` | [`CollectionCustomizationContext`](../wiki/@forestadmin.datasource-toolkit.CollectionCustomizationContext)<`S`, `N`\> |

#### Returns

`unknown`[] \| `Promise`<`unknown`[]\>

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:14](https://github.com/ForestAdmin/agent-nodejs/blob/d9a68f8/packages/datasource-toolkit/src/decorators/computed/types.ts#L14)
