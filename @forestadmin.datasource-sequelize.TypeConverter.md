# Class: TypeConverter

[@forestadmin/datasource-sequelize](../wiki/@forestadmin.datasource-sequelize).TypeConverter

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-sequelize.TypeConverter#constructor)

### Methods

- [fromColumnType](../wiki/@forestadmin.datasource-sequelize.TypeConverter#fromcolumntype)
- [fromDataType](../wiki/@forestadmin.datasource-sequelize.TypeConverter#fromdatatype)
- [operatorsForDataType](../wiki/@forestadmin.datasource-sequelize.TypeConverter#operatorsfordatatype)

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

[packages/datasource-sequelize/src/utils/type-converter.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/b35dfbc/packages/datasource-sequelize/src/utils/type-converter.ts#L24)

___

### fromDataType

▸ `Static` **fromDataType**(`dataType`): `ColumnType`

#### Parameters

| Name | Type |
| :------ | :------ |
| `dataType` | `AbstractDataTypeConstructor` \| `ArrayDataType`<`AbstractDataTypeConstructor`\> |

#### Returns

`ColumnType`

#### Defined in

[packages/datasource-sequelize/src/utils/type-converter.ts:70](https://github.com/ForestAdmin/agent-nodejs/blob/b35dfbc/packages/datasource-sequelize/src/utils/type-converter.ts#L70)

___

### operatorsForDataType

▸ `Static` **operatorsForDataType**(`dataType`): `Set`<``"Equal"`` \| ``"NotEqual"`` \| ``"LessThan"`` \| ``"GreaterThan"`` \| ``"Like"`` \| ``"NotContains"`` \| ``"LongerThan"`` \| ``"ShorterThan"`` \| ``"IncludesAll"`` \| ``"Today"`` \| ``"Yesterday"`` \| ``"PreviousMonth"`` \| ``"PreviousQuarter"`` \| ``"PreviousWeek"`` \| ``"PreviousYear"`` \| ``"PreviousMonthToDate"`` \| ``"PreviousQuarterToDate"`` \| ``"PreviousWeekToDate"`` \| ``"PreviousXDaysToDate"`` \| ``"PreviousXDays"`` \| ``"PreviousYearToDate"`` \| ``"Present"`` \| ``"Blank"`` \| ``"Missing"`` \| ``"In"`` \| ``"NotIn"`` \| ``"StartsWith"`` \| ``"EndsWith"`` \| ``"Contains"`` \| ``"Before"`` \| ``"After"`` \| ``"AfterXHoursAgo"`` \| ``"BeforeXHoursAgo"`` \| ``"Future"`` \| ``"Past"``\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `dataType` | `AbstractDataTypeConstructor` \| `ArrayDataType`<`AbstractDataTypeConstructor`\> |

#### Returns

`Set`<``"Equal"`` \| ``"NotEqual"`` \| ``"LessThan"`` \| ``"GreaterThan"`` \| ``"Like"`` \| ``"NotContains"`` \| ``"LongerThan"`` \| ``"ShorterThan"`` \| ``"IncludesAll"`` \| ``"Today"`` \| ``"Yesterday"`` \| ``"PreviousMonth"`` \| ``"PreviousQuarter"`` \| ``"PreviousWeek"`` \| ``"PreviousYear"`` \| ``"PreviousMonthToDate"`` \| ``"PreviousQuarterToDate"`` \| ``"PreviousWeekToDate"`` \| ``"PreviousXDaysToDate"`` \| ``"PreviousXDays"`` \| ``"PreviousYearToDate"`` \| ``"Present"`` \| ``"Blank"`` \| ``"Missing"`` \| ``"In"`` \| ``"NotIn"`` \| ``"StartsWith"`` \| ``"EndsWith"`` \| ``"Contains"`` \| ``"Before"`` \| ``"After"`` \| ``"AfterXHoursAgo"`` \| ``"BeforeXHoursAgo"`` \| ``"Future"`` \| ``"Past"``\>

#### Defined in

[packages/datasource-sequelize/src/utils/type-converter.ts:96](https://github.com/ForestAdmin/agent-nodejs/blob/b35dfbc/packages/datasource-sequelize/src/utils/type-converter.ts#L96)
