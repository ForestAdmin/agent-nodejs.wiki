# Interface: ComputedDefinition

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).ComputedDefinition

## Table of contents

### Properties

- [columnType](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition#columntype)
- [defaultValue](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition#defaultvalue)
- [dependencies](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition#dependencies)
- [enumValues](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition#enumvalues)
- [isRequired](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition#isrequired)

### Methods

- [getValues](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition#getvalues)

## Properties

### columnType

• `Readonly` **columnType**: [`ColumnType`](../wiki/@forestadmin.datasource-toolkit#columntype)

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:6](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/decorators/computed/types.ts#L6)

___

### defaultValue

• `Optional` `Readonly` **defaultValue**: `unknown`

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:9](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/decorators/computed/types.ts#L9)

___

### dependencies

• `Readonly` **dependencies**: `string`[]

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:7](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/decorators/computed/types.ts#L7)

___

### enumValues

• `Optional` `Readonly` **enumValues**: `string`[]

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:10](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/decorators/computed/types.ts#L10)

___

### isRequired

• `Optional` `Readonly` **isRequired**: `boolean`

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:8](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/decorators/computed/types.ts#L8)

## Methods

### getValues

▸ **getValues**(`records`, `context`): `unknown`[] \| `Promise`<`unknown`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `records` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata)[] |
| `context` | `default` |

#### Returns

`unknown`[] \| `Promise`<`unknown`[]\>

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/1421c6d/packages/datasource-toolkit/src/decorators/computed/types.ts#L12)
