# Class: TypeConverter

[@forestadmin/datasource-sequelize](../wiki/@forestadmin.datasource-sequelize).TypeConverter

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-sequelize.TypeConverter#constructor-1)

### Methods

- [fromColumnType](../wiki/@forestadmin.datasource-sequelize.TypeConverter#fromcolumntype-1)
- [fromDataType](../wiki/@forestadmin.datasource-sequelize.TypeConverter#fromdatatype-1)
- [operatorsForColumnType](../wiki/@forestadmin.datasource-sequelize.TypeConverter#operatorsforcolumntype-1)

## Constructors

### constructor

• **new TypeConverter**()

## Methods

### fromColumnType

▸ `Static` **fromColumnType**(`columnType`): `AbstractDataTypeConstructor`

#### Parameters

| Name | Type |
| :------ | :------ |
| `columnType` | `PrimitiveTypes` |

#### Returns

`AbstractDataTypeConstructor`

#### Defined in

[packages/datasource-sequelize/src/utils/type-converter.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-sequelize/src/utils/type-converter.ts#L24)

___

### fromDataType

▸ `Static` **fromDataType**(`dataType`): `ColumnType`

#### Parameters

| Name | Type |
| :------ | :------ |
| `dataType` | `AbstractDataType` |

#### Returns

`ColumnType`

#### Defined in

[packages/datasource-sequelize/src/utils/type-converter.ts:73](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-sequelize/src/utils/type-converter.ts#L73)

___

### operatorsForColumnType

▸ `Static` **operatorsForColumnType**(`columnType`): `Set`<``"Equal"`` \| ``"NotEqual"`` \| ``"LessThan"`` \| ``"GreaterThan"`` \| ``"Like"`` \| ``"ILike"`` \| ``"NotContains"`` \| ``"LongerThan"`` \| ``"ShorterThan"`` \| ``"IncludesAll"`` \| ``"Today"`` \| ``"Yesterday"`` \| ``"PreviousMonth"`` \| ``"PreviousQuarter"`` \| ``"PreviousWeek"`` \| ``"PreviousYear"`` \| ``"PreviousMonthToDate"`` \| ``"PreviousQuarterToDate"`` \| ``"PreviousWeekToDate"`` \| ``"PreviousXDaysToDate"`` \| ``"PreviousXDays"`` \| ``"PreviousYearToDate"`` \| ``"Present"`` \| ``"Blank"`` \| ``"Missing"`` \| ``"In"`` \| ``"NotIn"`` \| ``"StartsWith"`` \| ``"EndsWith"`` \| ``"Contains"`` \| ``"IStartsWith"`` \| ``"IEndsWith"`` \| ``"IContains"`` \| ``"Before"`` \| ``"After"`` \| ``"AfterXHoursAgo"`` \| ``"BeforeXHoursAgo"`` \| ``"Future"`` \| ``"Past"``\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `columnType` | `ColumnType` |

#### Returns

`Set`<``"Equal"`` \| ``"NotEqual"`` \| ``"LessThan"`` \| ``"GreaterThan"`` \| ``"Like"`` \| ``"ILike"`` \| ``"NotContains"`` \| ``"LongerThan"`` \| ``"ShorterThan"`` \| ``"IncludesAll"`` \| ``"Today"`` \| ``"Yesterday"`` \| ``"PreviousMonth"`` \| ``"PreviousQuarter"`` \| ``"PreviousWeek"`` \| ``"PreviousYear"`` \| ``"PreviousMonthToDate"`` \| ``"PreviousQuarterToDate"`` \| ``"PreviousWeekToDate"`` \| ``"PreviousXDaysToDate"`` \| ``"PreviousXDays"`` \| ``"PreviousYearToDate"`` \| ``"Present"`` \| ``"Blank"`` \| ``"Missing"`` \| ``"In"`` \| ``"NotIn"`` \| ``"StartsWith"`` \| ``"EndsWith"`` \| ``"Contains"`` \| ``"IStartsWith"`` \| ``"IEndsWith"`` \| ``"IContains"`` \| ``"Before"`` \| ``"After"`` \| ``"AfterXHoursAgo"`` \| ``"BeforeXHoursAgo"`` \| ``"Future"`` \| ``"Past"``\>

#### Defined in

[packages/datasource-sequelize/src/utils/type-converter.ts:91](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-sequelize/src/utils/type-converter.ts#L91)
