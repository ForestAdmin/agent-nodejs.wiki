# Class: Collection<S, N\>

[@forestadmin/agent](../wiki/@forestadmin.agent).Collection

## Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `TSchema` = `TSchema` |
| `N` | extends `TCollectionName`<`S`\> = `TCollectionName`<`S`\> |

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.agent.Collection#constructor-1)

### Methods

- [addAction](../wiki/@forestadmin.agent.Collection#addaction-1)
- [addExternalRelation](../wiki/@forestadmin.agent.Collection#addexternalrelation-1)
- [addField](../wiki/@forestadmin.agent.Collection#addfield-1)
- [addFieldValidation](../wiki/@forestadmin.agent.Collection#addfieldvalidation-1)
- [addHook](../wiki/@forestadmin.agent.Collection#addhook-1)
- [addManyToManyRelation](../wiki/@forestadmin.agent.Collection#addmanytomanyrelation-1)
- [addManyToOneRelation](../wiki/@forestadmin.agent.Collection#addmanytoonerelation-1)
- [addOneToManyRelation](../wiki/@forestadmin.agent.Collection#addonetomanyrelation-1)
- [addOneToOneRelation](../wiki/@forestadmin.agent.Collection#addonetoonerelation-1)
- [addSegment](../wiki/@forestadmin.agent.Collection#addsegment-1)
- [disableCount](../wiki/@forestadmin.agent.Collection#disablecount-1)
- [emulateFieldFiltering](../wiki/@forestadmin.agent.Collection#emulatefieldfiltering-1)
- [emulateFieldOperator](../wiki/@forestadmin.agent.Collection#emulatefieldoperator-1)
- [emulateFieldSorting](../wiki/@forestadmin.agent.Collection#emulatefieldsorting-1)
- [importField](../wiki/@forestadmin.agent.Collection#importfield-1)
- [removeField](../wiki/@forestadmin.agent.Collection#removefield-1)
- [renameField](../wiki/@forestadmin.agent.Collection#renamefield-1)
- [replaceFieldOperator](../wiki/@forestadmin.agent.Collection#replacefieldoperator-1)
- [replaceFieldSorting](../wiki/@forestadmin.agent.Collection#replacefieldsorting-1)
- [replaceFieldWriting](../wiki/@forestadmin.agent.Collection#replacefieldwriting-1)
- [replaceSearch](../wiki/@forestadmin.agent.Collection#replacesearch-1)

## Constructors

### constructor

• **new Collection**<`S`, `N`\>(`stack`, `name`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `TSchema` = `TSchema` |
| `N` | extends `string` = `Extract`<keyof `S`, `string`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `stack` | `default` |
| `name` | `string` |

#### Defined in

[packages/agent/src/builder/collection.ts:35](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L35)

## Methods

### addAction

▸ **addAction**(`name`, `definition`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Add a new action on the collection.

**`example`**
.addAction('is live', {
   scope: 'Single',
   execute: async (context, resultBuilder) => {
     return resultBuilder.success(`Is live!`);
   },
 })

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the action |
| `definition` | `Action`<`S`, `N`\> | the definition of the action |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:152](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L152)

___

### addExternalRelation

▸ **addExternalRelation**(`name`, `definition`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Add a virtual collection into the related data of a record.

**`example`**
.addExternalRelation('states', {
  schema: { code: 'Number', name: 'String' },
  listRecords: ({ id }) => {
    return record.id == 34 ?
     [{ code: 'AL', name: 'Alabama' }, { code: 'AK', name: 'Alaska' }] :
     [{ code: 'AZ', name: 'Arizona' }, { code: 'TX', name: 'Texas' }];
  }
})

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | name of the relation |
| `definition` | `OneToManyEmbeddedDefinition`<`S`, `N`\> | the definition of the new relation |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:317](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L317)

___

### addField

▸ **addField**(`name`, `definition`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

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
| `definition` | `FieldDefinition`<`S`, `N`\> | The definition of the field |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:172](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L172)

___

### addFieldValidation

▸ **addFieldValidation**(`name`, `operator`, `value?`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Add a new validator to the edition form of a given field

**`example`**
.addFieldValidation('firstName', 'LongerThan', 2);

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `Extract`<keyof `S`[`N`][``"plain"``], `string`\> | The name of the field |
| `operator` | ``"Equal"`` \| ``"NotEqual"`` \| ``"LessThan"`` \| ``"GreaterThan"`` \| ``"Like"`` \| ``"ILike"`` \| ``"NotContains"`` \| ``"LongerThan"`` \| ``"ShorterThan"`` \| ``"IncludesAll"`` \| ``"Today"`` \| ``"Yesterday"`` \| ``"PreviousMonth"`` \| ``"PreviousQuarter"`` \| ``"PreviousWeek"`` \| ``"PreviousYear"`` \| ``"PreviousMonthToDate"`` \| ``"PreviousQuarterToDate"`` \| ``"PreviousWeekToDate"`` \| ``"PreviousXDaysToDate"`` \| ``"PreviousXDays"`` \| ``"PreviousYearToDate"`` \| ``"Present"`` \| ``"Blank"`` \| ``"Missing"`` \| ``"In"`` \| ``"NotIn"`` \| ``"StartsWith"`` \| ``"EndsWith"`` \| ``"Contains"`` \| ``"IStartsWith"`` \| ``"IEndsWith"`` \| ``"IContains"`` \| ``"Before"`` \| ``"After"`` \| ``"AfterXHoursAgo"`` \| ``"BeforeXHoursAgo"`` \| ``"Future"`` \| ``"Past"`` | The validator that you wish to add |
| `value?` | `unknown` | A configuration value that the validator may need |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:191](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L191)

___

### addHook

▸ **addHook**<`P`, `T`\>(`position`, `type`, `handler`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `P` | extends `HookPosition` |
| `T` | extends ``"List"`` \| ``"Create"`` \| ``"Update"`` \| ``"Delete"`` \| ``"Aggregate"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `position` | `P` |
| `type` | `T` |
| `handler` | `HookHandler`<`HooksContext`<`S`, `N`\>[`P`][`T`], `void`, `TSchema`, `string`\> |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:491](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L491)

___

### addManyToManyRelation

▸ **addManyToManyRelation**<`Foreign`, `Through`\>(`name`, `foreignCollection`, `throughCollection`, `options`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Add a many to many relation to the collection

**`example`**
dvds.addManyToManyRelation('rentalsOfThisDvd', 'rentals', 'dvdRentals', {
  originKey: 'dvdId',
  foreignKey: 'rentalId'
})

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Foreign` | extends `string` |
| `Through` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | name of the new relation |
| `foreignCollection` | `Foreign` | name of the targeted collection |
| `throughCollection` | `Through` | name of the intermediary collection |
| `options` | `Object` | extra information about the relation |
| `options.foreignKey` | `Extract`<keyof `S`[`Through`][``"plain"``], `string`\> | - |
| `options.foreignKeyTarget?` | `Extract`<keyof `S`[`Foreign`][``"plain"``], `string`\> | - |
| `options.originKey` | `Extract`<keyof `S`[`Through`][``"plain"``], `string`\> | - |
| `options.originKeyTarget?` | `Extract`<keyof `S`[`N`][``"plain"``], `string`\> | - |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:278](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L278)

___

### addManyToOneRelation

▸ **addManyToOneRelation**<`T`\>(`name`, `foreignCollection`, `options`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Add a many to one relation to the collection

**`example`**
books.addManyToOneRelation('myAuthor', 'persons', { foreignKey: 'authorId' })

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | name of the new relation |
| `foreignCollection` | `T` | name of the targeted collection |
| `options` | `Object` | extra information about the relation |
| `options.foreignKey` | `Extract`<keyof `S`[`N`][``"plain"``], `string`\> | - |
| `options.foreignKeyTarget?` | `Extract`<keyof `S`[`T`][``"plain"``], `string`\> | - |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:205](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L205)

___

### addOneToManyRelation

▸ **addOneToManyRelation**<`T`\>(`name`, `foreignCollection`, `options`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Add a one to many relation to the collection

**`example`**
persons.addOneToManyRelation('writtenBooks', 'books', { originKey: 'authorId' })

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | name of the new relation |
| `foreignCollection` | `T` | name of the targeted collection |
| `options` | `Object` | extra information about the relation |
| `options.originKey` | `Extract`<keyof `S`[`T`][``"plain"``], `string`\> | - |
| `options.originKeyTarget?` | `Extract`<keyof `S`[`N`][``"plain"``], `string`\> | - |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:228](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L228)

___

### addOneToOneRelation

▸ **addOneToOneRelation**<`T`\>(`name`, `foreignCollection`, `options`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Add a one to one relation to the collection

**`example`**
persons.addOneToOneRelation('bestFriend', 'persons', { originKey: 'bestFriendId' })

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | name of the new relation |
| `foreignCollection` | `T` | name of the targeted collection |
| `options` | `Object` | extra information about the relation |
| `options.originKey` | `Extract`<keyof `S`[`T`][``"plain"``], `string`\> | - |
| `options.originKeyTarget?` | `Extract`<keyof `S`[`N`][``"plain"``], `string`\> | - |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:251](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L251)

___

### addSegment

▸ **addSegment**(`name`, `definition`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Add a new segment on the collection.

**`example`**
.addSegment(
   'Wrote more than 2 books',
   { field: 'booksCount', operator: 'GreaterThan', value: 2 }
);

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the segment |
| `definition` | `SegmentDefinition`<`S`, `N`\> | a function used to generate a condition tree or a condition tree |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:340](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L340)

___

### disableCount

▸ **disableCount**(): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Disable count in list view pagination for improved performance.

**`example`**
.disableCount()

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:46](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L46)

___

### emulateFieldFiltering

▸ **emulateFieldFiltering**(`name`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Enable filtering on a specific field using emulation.
As for all the emulation method, the field filtering will be done in-memory.

**`example`**
.emulateFieldFiltering('aField');

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `Extract`<keyof `S`[`N`][``"plain"``], `string`\> | the name of the field to enable emulation on |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:388](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L388)

___

### emulateFieldOperator

▸ **emulateFieldOperator**(`name`, `operator`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Enable filtering on a specific field with a specific operator using emulation.
As for all the emulation method, the field filtering will be done in-memory.

**`example`**
.emulateFieldOperator('aField', 'In');

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `Extract`<keyof `S`[`N`][``"plain"``], `string`\> | the name of the field to enable emulation on |
| `operator` | ``"Equal"`` \| ``"NotEqual"`` \| ``"LessThan"`` \| ``"GreaterThan"`` \| ``"Like"`` \| ``"ILike"`` \| ``"NotContains"`` \| ``"LongerThan"`` \| ``"ShorterThan"`` \| ``"IncludesAll"`` \| ``"Today"`` \| ``"Yesterday"`` \| ``"PreviousMonth"`` \| ``"PreviousQuarter"`` \| ``"PreviousWeek"`` \| ``"PreviousYear"`` \| ``"PreviousMonthToDate"`` \| ``"PreviousQuarterToDate"`` \| ``"PreviousWeekToDate"`` \| ``"PreviousXDaysToDate"`` \| ``"PreviousXDays"`` \| ``"PreviousYearToDate"`` \| ``"Present"`` \| ``"Blank"`` \| ``"Missing"`` \| ``"In"`` \| ``"NotIn"`` \| ``"StartsWith"`` \| ``"EndsWith"`` \| ``"Contains"`` \| ``"IStartsWith"`` \| ``"IEndsWith"`` \| ``"IContains"`` \| ``"Before"`` \| ``"After"`` \| ``"AfterXHoursAgo"`` \| ``"BeforeXHoursAgo"`` \| ``"Future"`` \| ``"Past"`` | the operator to emulate |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:409](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L409)

___

### emulateFieldSorting

▸ **emulateFieldSorting**(`name`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Enable sorting on a specific field using emulation.
As for all the emulation method, the field sorting will be done in-memory.

**`example`**
.emulateFieldSorting('fullName');

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `Extract`<keyof `S`[`N`][``"plain"``], `string`\> | the name of the field to enable emulation on |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:353](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L353)

___

### importField

▸ **importField**(`name`, `options`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Import a field from a many to one or one to one relation.

**`example`**
.importField('authorName', { path: 'author:fullName' })

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the field that will be created on the collection |
| `options` | `Object` | options to import the field |
| `options.beforeRelations?` | `boolean` | - |
| `options.path` | `TFieldName`<`S`, `N`\> | - |
| `options.readonly?` | `boolean` | - |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:60](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L60)

___

### removeField

▸ **removeField**(...`names`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Remove field by setting its visibility to false.

**`example`**
.removeField('aFieldToRemove', 'anotherFieldToRemove');

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...names` | `Extract`<keyof `S`[`N`][``"plain"``], `string`\>[] | the fields to remove |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:133](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L133)

___

### renameField

▸ **renameField**(`oldName`, `newName`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Allow to rename a field of a given collection.

**`example`**
.renameField('theCurrentNameOfTheField', 'theNewNameOfTheField');

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `oldName` | `Extract`<keyof `S`[`N`][``"plain"``], `string`\> | the current name of the field in a given collection |
| `newName` | `string` | the new name of the field |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:121](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L121)

___

### replaceFieldOperator

▸ **replaceFieldOperator**<`C`\>(`name`, `operator`, `replacer`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Replace an implementation for a specific operator on a specific field.
The operator replacement will be done by the datasource.

**`example`**
.replaceFieldOperator('fullName', 'Contains', (value) => {
   return {
     aggregator: 'Or',
     conditions: [{
       field: 'firstName',
       operator: 'Contains',
       value
     }, {
       field: 'lastName',
       operator: 'Contains',
       value
     }]
   }
});

#### Type parameters

| Name | Type |
| :------ | :------ |
| `C` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `C` | the name of the field to filter on |
| `operator` | ``"Equal"`` \| ``"NotEqual"`` \| ``"LessThan"`` \| ``"GreaterThan"`` \| ``"Like"`` \| ``"ILike"`` \| ``"NotContains"`` \| ``"LongerThan"`` \| ``"ShorterThan"`` \| ``"IncludesAll"`` \| ``"Today"`` \| ``"Yesterday"`` \| ``"PreviousMonth"`` \| ``"PreviousQuarter"`` \| ``"PreviousWeek"`` \| ``"PreviousYear"`` \| ``"PreviousMonthToDate"`` \| ``"PreviousQuarterToDate"`` \| ``"PreviousWeekToDate"`` \| ``"PreviousXDaysToDate"`` \| ``"PreviousXDays"`` \| ``"PreviousYearToDate"`` \| ``"Present"`` \| ``"Blank"`` \| ``"Missing"`` \| ``"In"`` \| ``"NotIn"`` \| ``"StartsWith"`` \| ``"EndsWith"`` \| ``"Contains"`` \| ``"IStartsWith"`` \| ``"IEndsWith"`` \| ``"IContains"`` \| ``"Before"`` \| ``"After"`` \| ``"AfterXHoursAgo"`` \| ``"BeforeXHoursAgo"`` \| ``"Future"`` \| ``"Past"`` | the operator to replace |
| `replacer` | `OperatorReplacer`<`S`, `N`, `C`\> | the proposed implementation |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:441](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L441)

___

### replaceFieldSorting

▸ **replaceFieldSorting**(`name`, `equivalentSort`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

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
| `name` | `Extract`<keyof `S`[`N`][``"plain"``], `string`\> | the name of the field to enable sort |
| `equivalentSort` | `PlainSortClause`<`S`, `N`\>[] | the sort equivalent |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:373](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L373)

___

### replaceFieldWriting

▸ **replaceFieldWriting**<`C`\>(`name`, `definition`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Replace the write behavior of a field.

**`example`**
.replaceFieldWriting('fullName', fullName => {
  const [firstName, lastName] = fullName.split(' ');
  return { firstName, lastName };
});

#### Type parameters

| Name | Type |
| :------ | :------ |
| `C` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `C` | the name of the field |
| `definition` | `WriteDefinition`<`S`, `N`, `C`\> | the function or a value to represent the write behavior |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:465](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L465)

___

### replaceSearch

▸ **replaceSearch**(`definition`): [`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

Replace the behavior of the search bar

**`example`**
.replaceSearch(async (searchString) => {
  return { field: 'name', operator: 'Contains', value: searchString };
});

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `definition` | `SearchReplacer`<`S`, `N`\> | handler to describe the new behavior |

#### Returns

[`Collection`](../wiki/@forestadmin.agent.Collection)<`S`, `N`\>

#### Defined in

[packages/agent/src/builder/collection.ts:482](https://github.com/ForestAdmin/agent-nodejs/blob/aaf3788/packages/agent/src/builder/collection.ts#L482)
