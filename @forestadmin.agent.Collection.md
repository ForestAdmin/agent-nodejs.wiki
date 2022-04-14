# Class: Collection

[@forestadmin/agent](../wiki/@forestadmin.agent).Collection

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.agent.Collection#constructor)

### Methods

- [addAction](../wiki/@forestadmin.agent.Collection#addaction)
- [addField](../wiki/@forestadmin.agent.Collection#addfield)
- [addRelation](../wiki/@forestadmin.agent.Collection#addrelation)
- [addSegment](../wiki/@forestadmin.agent.Collection#addsegment)
- [emulateFieldFiltering](../wiki/@forestadmin.agent.Collection#emulatefieldfiltering)
- [emulateFieldOperator](../wiki/@forestadmin.agent.Collection#emulatefieldoperator)
- [emulateFieldSorting](../wiki/@forestadmin.agent.Collection#emulatefieldsorting)
- [importField](../wiki/@forestadmin.agent.Collection#importfield)
- [removeField](../wiki/@forestadmin.agent.Collection#removefield)
- [renameField](../wiki/@forestadmin.agent.Collection#renamefield)
- [replaceFieldOperator](../wiki/@forestadmin.agent.Collection#replacefieldoperator)
- [replaceFieldSorting](../wiki/@forestadmin.agent.Collection#replacefieldsorting)
- [replaceFieldWriting](../wiki/@forestadmin.agent.Collection#replacefieldwriting)

## Constructors

### constructor

• **new Collection**(`agentBuilder`, `name`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `agentBuilder` | [`default`](../wiki/@forestadmin.agent.default) |
| `name` | `string` |

#### Defined in

[packages/agent/src/builder/collection.ts:21](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L21)

## Methods

### addAction

▸ **addAction**(`name`, `definition`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Add a new action on the collection.

**`example`**
.addAction('is live', {
   scope: 'Single',
   execute: async (context, responseBuilder) => {
     return responseBuilder.success(`Is live!`);
   },
 })

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the action |
| `definition` | `Action` | the definition of the action |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:97](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L97)

___

### addField

▸ **addField**(`name`, `definition`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Add a new field on the collection.

**`example`**
.addField('fullName', {
   columnType: 'String',
   dependencies: ['firstName', 'lastName'],
   getValues: (records) => records.map(record => `${record.lastName} ${record.firstName}`),
});

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the field |
| `definition` | `FieldDefinition` | The definition of the field |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:114](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L114)

___

### addRelation

▸ **addRelation**(`name`, `definition`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Add a relation between two collections.

**`example`**
.addRelation('author', {
  type: 'ManyToOne',
  foreignCollection: 'persons',
  foreignKey: 'authorId'
});

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | name of the new relation |
| `definition` | `PartialRelationSchema` | definition of the new relation |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:136](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L136)

___

### addSegment

▸ **addSegment**(`name`, `definition`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Add a new segment on the collection.

**`example`**
.addSegment(
   'Wrote more than 2 books',
   new ConditionTreeLeaf('booksCount', 'GreaterThan', 2),
);

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the segment |
| `definition` | `SegmentDefinition` | a function used to generate a condition tree or a condition tree |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:153](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L153)

___

### emulateFieldFiltering

▸ **emulateFieldFiltering**(`name`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Enable filtering on a specific field using emulation.
As for all the emulation method, the field filtering will be done in-memory.

**`example`**
.emulateFieldFiltering('aField');

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the field to enable emulation on |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:201](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L201)

___

### emulateFieldOperator

▸ **emulateFieldOperator**(`name`, `operator`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Enable filtering on a specific field with a specific operator using emulation.
As for all the emulation method, the field filtering will be done in-memory.

**`example`**
.emulateFieldOperator('aField', 'In');

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the field to enable emulation on |
| `operator` | ``"Equal"`` \| ``"NotEqual"`` \| ``"LessThan"`` \| ``"GreaterThan"`` \| ``"Like"`` \| ``"NotContains"`` \| ``"LongerThan"`` \| ``"ShorterThan"`` \| ``"IncludesAll"`` \| ``"Today"`` \| ``"Yesterday"`` \| ``"PreviousMonth"`` \| ``"PreviousQuarter"`` \| ``"PreviousWeek"`` \| ``"PreviousYear"`` \| ``"PreviousMonthToDate"`` \| ``"PreviousQuarterToDate"`` \| ``"PreviousWeekToDate"`` \| ``"PreviousXDaysToDate"`` \| ``"PreviousXDays"`` \| ``"PreviousYearToDate"`` \| ``"Present"`` \| ``"Blank"`` \| ``"Missing"`` \| ``"In"`` \| ``"NotIn"`` \| ``"StartsWith"`` \| ``"EndsWith"`` \| ``"Contains"`` \| ``"Before"`` \| ``"After"`` \| ``"AfterXHoursAgo"`` \| ``"BeforeXHoursAgo"`` \| ``"Future"`` \| ``"Past"`` | the operator to emulate |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:222](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L222)

___

### emulateFieldSorting

▸ **emulateFieldSorting**(`name`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Enable sorting on a specific field using emulation.
As for all the emulation method, the field sorting will be done in-memory.

**`example`**
.emulateFieldSorting('fullName');

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the field to enable emulation on |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:166](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L166)

___

### importField

▸ **importField**(`name`, `options`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Import a field from a many to one or one to one relation.

**`example`**
.importField('authorName', { path: 'author:fullName' })

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the field that will be created on the collection |
| `options` | `Object` | options to import the field |
| `options.beforeRelations?` | `boolean` | - |
| `options.path` | `string` | - |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:34](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L34)

___

### removeField

▸ **removeField**(...`names`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Remove field by setting its visibility to false.

**`example`**
.removeField('aFieldToRemove', 'anOtherFieldToRemove');

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...names` | `string`[] | the fields to remove |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:78](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L78)

___

### renameField

▸ **renameField**(`oldName`, `newName`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Allow to rename a field of a given collection.

**`example`**
.renameField('theCurrentNameOfTheField', 'theNewNameOfTheField');

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `oldName` | `string` | the current name of the field in a given collection |
| `newName` | `string` | the new name of the field |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:66](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L66)

___

### replaceFieldOperator

▸ **replaceFieldOperator**(`name`, `operator`, `replacer`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Replace an implementation for a specific operator on a specific field.
The operator replacement will be done by the datasource.

**`example`**
.replaceFieldOperator('booksCount', 'Equal', ({ value }) => new ConditionTreeNot(
  new ConditionTreeLeaf('booksCount', 'Equal', value),
));

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the field to filter on |
| `operator` | ``"Equal"`` \| ``"NotEqual"`` \| ``"LessThan"`` \| ``"GreaterThan"`` \| ``"Like"`` \| ``"NotContains"`` \| ``"LongerThan"`` \| ``"ShorterThan"`` \| ``"IncludesAll"`` \| ``"Today"`` \| ``"Yesterday"`` \| ``"PreviousMonth"`` \| ``"PreviousQuarter"`` \| ``"PreviousWeek"`` \| ``"PreviousYear"`` \| ``"PreviousMonthToDate"`` \| ``"PreviousQuarterToDate"`` \| ``"PreviousWeekToDate"`` \| ``"PreviousXDaysToDate"`` \| ``"PreviousXDays"`` \| ``"PreviousYearToDate"`` \| ``"Present"`` \| ``"Blank"`` \| ``"Missing"`` \| ``"In"`` \| ``"NotIn"`` \| ``"StartsWith"`` \| ``"EndsWith"`` \| ``"Contains"`` \| ``"Before"`` \| ``"After"`` \| ``"AfterXHoursAgo"`` \| ``"BeforeXHoursAgo"`` \| ``"Future"`` \| ``"Past"`` | the operator to replace |
| `replacer` | `OperatorReplacer` | the proposed implementation |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:243](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L243)

___

### replaceFieldSorting

▸ **replaceFieldSorting**(`name`, `equivalentSort`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Replace an implementation for the sorting.
The field sorting will be done by the datasource.

**`example`**
.replaceFieldSorting(
  'fullName',
  [
    { field: 'firstName', ascending: true },
    { field: 'lastName',  ascending: true },
  ]
)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the field to enable sort |
| `equivalentSort` | `PlainSortClause`[] | the sort equivalent |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:186](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L186)

___

### replaceFieldWriting

▸ **replaceFieldWriting**(`name`, `definition`): [`Collection`](../wiki/@forestadmin.agent.Collection)

Replace the write behavior of a field.

**`example`**
.replaceFieldWriting('fullName', ({ patch: fullName }) => {
  const [firstName, lastName] = fullName.split(' ');
  return { firstName, lastName };
});

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the field |
| `definition` | `WriteDefinition` | the function or a value to represent the write behavior |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)

#### Defined in

[packages/agent/src/builder/collection.ts:263](https://github.com/ForestAdmin/agent-nodejs/blob/cf9bfbf/packages/agent/src/builder/collection.ts#L263)
