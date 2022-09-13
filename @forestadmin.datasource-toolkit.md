# Module: @forestadmin/datasource-toolkit

## Table of contents

### Classes

- [ActionCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator)
- [Aggregation](../wiki/@forestadmin.datasource-toolkit.Aggregation)
- [BaseCollection](../wiki/@forestadmin.datasource-toolkit.BaseCollection)
- [BaseDataSource](../wiki/@forestadmin.datasource-toolkit.BaseDataSource)
- [ChartDataSourceDecorator](../wiki/@forestadmin.datasource-toolkit.ChartDataSourceDecorator)
- [CollectionCustomizationContext](../wiki/@forestadmin.datasource-toolkit.CollectionCustomizationContext)
- [CollectionUtils](../wiki/@forestadmin.datasource-toolkit.CollectionUtils)
- [CompositeDatasource](../wiki/@forestadmin.datasource-toolkit.CompositeDatasource)
- [ComputedCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator)
- [ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree)
- [ConditionTreeBranch](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch)
- [ConditionTreeFactory](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory)
- [ConditionTreeLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf)
- [ConditionTreeValidator](../wiki/@forestadmin.datasource-toolkit.ConditionTreeValidator)
- [DataSourceDecorator](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator)
- [EmptyCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.EmptyCollectionDecorator)
- [FieldValidator](../wiki/@forestadmin.datasource-toolkit.FieldValidator)
- [Filter](../wiki/@forestadmin.datasource-toolkit.Filter)
- [FilterFactory](../wiki/@forestadmin.datasource-toolkit.FilterFactory)
- [ForbiddenError](../wiki/@forestadmin.datasource-toolkit.ForbiddenError)
- [HookCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.HookCollectionDecorator)
- [OperatorsEmulateCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.OperatorsEmulateCollectionDecorator)
- [OperatorsReplaceCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.OperatorsReplaceCollectionDecorator)
- [Page](../wiki/@forestadmin.datasource-toolkit.Page)
- [PaginatedFilter](../wiki/@forestadmin.datasource-toolkit.PaginatedFilter)
- [Projection](../wiki/@forestadmin.datasource-toolkit.Projection)
- [ProjectionFactory](../wiki/@forestadmin.datasource-toolkit.ProjectionFactory)
- [ProjectionValidator](../wiki/@forestadmin.datasource-toolkit.ProjectionValidator)
- [PublicationCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.PublicationCollectionDecorator)
- [RecordUtils](../wiki/@forestadmin.datasource-toolkit.RecordUtils)
- [RecordValidator](../wiki/@forestadmin.datasource-toolkit.RecordValidator)
- [RelationCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.RelationCollectionDecorator)
- [RenameCollectionDataSourceDecorator](../wiki/@forestadmin.datasource-toolkit.RenameCollectionDataSourceDecorator)
- [RenameFieldCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.RenameFieldCollectionDecorator)
- [SchemaCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.SchemaCollectionDecorator)
- [SchemaUtils](../wiki/@forestadmin.datasource-toolkit.SchemaUtils)
- [SearchCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator)
- [SegmentCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.SegmentCollectionDecorator)
- [Sort](../wiki/@forestadmin.datasource-toolkit.Sort)
- [SortEmulateCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator)
- [SortFactory](../wiki/@forestadmin.datasource-toolkit.SortFactory)
- [SortValidator](../wiki/@forestadmin.datasource-toolkit.SortValidator)
- [UnprocessableError](../wiki/@forestadmin.datasource-toolkit.UnprocessableError)
- [ValidationCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.ValidationCollectionDecorator)
- [ValidationError](../wiki/@forestadmin.datasource-toolkit.ValidationError)
- [WriteCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.WriteCollectionDecorator)

### Interfaces

- [ActionField](../wiki/@forestadmin.datasource-toolkit.ActionField)
- [Collection](../wiki/@forestadmin.datasource-toolkit.Collection)
- [ComputedDefinition](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition)
- [DataSource](../wiki/@forestadmin.datasource-toolkit.DataSource)
- [PlainAggregation](../wiki/@forestadmin.datasource-toolkit.PlainAggregation)

### Type aliases

- [ActionDefinition](../wiki/@forestadmin.datasource-toolkit#actiondefinition-1)
- [ActionFieldType](../wiki/@forestadmin.datasource-toolkit#actionfieldtype-1)
- [ActionResult](../wiki/@forestadmin.datasource-toolkit#actionresult-1)
- [ActionSchema](../wiki/@forestadmin.datasource-toolkit#actionschema-1)
- [ActionScope](../wiki/@forestadmin.datasource-toolkit#actionscope-1)
- [AggregateResult](../wiki/@forestadmin.datasource-toolkit#aggregateresult-1)
- [AggregationOperation](../wiki/@forestadmin.datasource-toolkit#aggregationoperation-1)
- [Aggregator](../wiki/@forestadmin.datasource-toolkit#aggregator-2)
- [AsyncLeafReplacer](../wiki/@forestadmin.datasource-toolkit#asyncleafreplacer-1)
- [Caller](../wiki/@forestadmin.datasource-toolkit#caller-1)
- [ChartDefinition](../wiki/@forestadmin.datasource-toolkit#chartdefinition-1)
- [CollectionSchema](../wiki/@forestadmin.datasource-toolkit#collectionschema-1)
- [ColumnSchema](../wiki/@forestadmin.datasource-toolkit#columnschema-1)
- [ColumnType](../wiki/@forestadmin.datasource-toolkit#columntype-3)
- [CompositeId](../wiki/@forestadmin.datasource-toolkit#compositeid-1)
- [DataSourceFactory](../wiki/@forestadmin.datasource-toolkit#datasourcefactory-1)
- [DataSourceSchema](../wiki/@forestadmin.datasource-toolkit#datasourceschema-1)
- [DateOperation](../wiki/@forestadmin.datasource-toolkit#dateoperation-1)
- [ErrorResult](../wiki/@forestadmin.datasource-toolkit#errorresult-1)
- [FieldSchema](../wiki/@forestadmin.datasource-toolkit#fieldschema-1)
- [FieldTypes](../wiki/@forestadmin.datasource-toolkit#fieldtypes-1)
- [File](../wiki/@forestadmin.datasource-toolkit#file-1)
- [FileResult](../wiki/@forestadmin.datasource-toolkit#fileresult-1)
- [FilterComponents](../wiki/@forestadmin.datasource-toolkit#filtercomponents-1)
- [HookHandler](../wiki/@forestadmin.datasource-toolkit#hookhandler-1)
- [HookPosition](../wiki/@forestadmin.datasource-toolkit#hookposition-1)
- [HookType](../wiki/@forestadmin.datasource-toolkit#hooktype-1)
- [HooksContext](../wiki/@forestadmin.datasource-toolkit#hookscontext-1)
- [Json](../wiki/@forestadmin.datasource-toolkit#json-1)
- [LeafCallback](../wiki/@forestadmin.datasource-toolkit#leafcallback-1)
- [LeafReplacer](../wiki/@forestadmin.datasource-toolkit#leafreplacer-1)
- [LeafTester](../wiki/@forestadmin.datasource-toolkit#leaftester-1)
- [Logger](../wiki/@forestadmin.datasource-toolkit#logger-1)
- [LoggerLevel](../wiki/@forestadmin.datasource-toolkit#loggerlevel-1)
- [ManyToManySchema](../wiki/@forestadmin.datasource-toolkit#manytomanyschema-1)
- [ManyToOneSchema](../wiki/@forestadmin.datasource-toolkit#manytooneschema-1)
- [OneToManySchema](../wiki/@forestadmin.datasource-toolkit#onetomanyschema-1)
- [OneToOneSchema](../wiki/@forestadmin.datasource-toolkit#onetooneschema-1)
- [Operator](../wiki/@forestadmin.datasource-toolkit#operator-2)
- [OperatorDefinition](../wiki/@forestadmin.datasource-toolkit#operatordefinition-1)
- [PaginatedFilterComponents](../wiki/@forestadmin.datasource-toolkit#paginatedfiltercomponents-1)
- [PlainConditionTree](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)
- [PlainConditionTreeBranch](../wiki/@forestadmin.datasource-toolkit#plainconditiontreebranch-1)
- [PlainConditionTreeLeaf](../wiki/@forestadmin.datasource-toolkit#plainconditiontreeleaf-1)
- [PlainFilter](../wiki/@forestadmin.datasource-toolkit#plainfilter-1)
- [PlainPaginatedFilter](../wiki/@forestadmin.datasource-toolkit#plainpaginatedfilter-1)
- [PlainSortClause](../wiki/@forestadmin.datasource-toolkit#plainsortclause-1)
- [PrimitiveTypes](../wiki/@forestadmin.datasource-toolkit#primitivetypes-1)
- [RecordData](../wiki/@forestadmin.datasource-toolkit#recorddata-1)
- [RedirectResult](../wiki/@forestadmin.datasource-toolkit#redirectresult-1)
- [RelationDefinition](../wiki/@forestadmin.datasource-toolkit#relationdefinition-1)
- [RelationSchema](../wiki/@forestadmin.datasource-toolkit#relationschema-1)
- [SearchDefinition](../wiki/@forestadmin.datasource-toolkit#searchdefinition-1)
- [SegmentDefinition](../wiki/@forestadmin.datasource-toolkit#segmentdefinition-1)
- [SuccessResult](../wiki/@forestadmin.datasource-toolkit#successresult-1)
- [TCollectionName](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)
- [TColumnName](../wiki/@forestadmin.datasource-toolkit#tcolumnname-1)
- [TFieldName](../wiki/@forestadmin.datasource-toolkit#tfieldname-1)
- [TFieldType](../wiki/@forestadmin.datasource-toolkit#tfieldtype-1)
- [TPartialFlatRow](../wiki/@forestadmin.datasource-toolkit#tpartialflatrow-1)
- [TPartialRow](../wiki/@forestadmin.datasource-toolkit#tpartialrow-1)
- [TPartialSimpleRow](../wiki/@forestadmin.datasource-toolkit#tpartialsimplerow-1)
- [TRow](../wiki/@forestadmin.datasource-toolkit#trow-1)
- [TSchema](../wiki/@forestadmin.datasource-toolkit#tschema-1)
- [TSimpleRow](../wiki/@forestadmin.datasource-toolkit#tsimplerow-1)
- [WebHookResult](../wiki/@forestadmin.datasource-toolkit#webhookresult-1)
- [WriteDefinition](../wiki/@forestadmin.datasource-toolkit#writedefinition-1)

## Type aliases

### ActionDefinition

Ƭ **ActionDefinition**<`S`, `N`\>: `ActionSingle`<`S`, `N`\> \| `ActionBulk`<`S`, `N`\> \| `ActionGlobal`<`S`, `N`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Defined in

[packages/datasource-toolkit/src/decorators/actions/types/actions.ts:39](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/decorators/actions/types/actions.ts#L39)

___

### ActionFieldType

Ƭ **ActionFieldType**: ``"Boolean"`` \| ``"Collection"`` \| ``"Date"`` \| ``"Dateonly"`` \| ``"Enum"`` \| ``"File"`` \| ``"Json"`` \| ``"Number"`` \| ``"String"`` \| ``"EnumList"`` \| ``"FileList"`` \| ``"NumberList"`` \| ``"StringList"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/action.ts#L24)

___

### ActionResult

Ƭ **ActionResult**: [`SuccessResult`](../wiki/@forestadmin.datasource-toolkit#successresult-1) \| [`ErrorResult`](../wiki/@forestadmin.datasource-toolkit#errorresult-1) \| [`WebHookResult`](../wiki/@forestadmin.datasource-toolkit#webhookresult-1) \| [`FileResult`](../wiki/@forestadmin.datasource-toolkit#fileresult-1) \| [`RedirectResult`](../wiki/@forestadmin.datasource-toolkit#redirectresult-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:71](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/action.ts#L71)

___

### ActionSchema

Ƭ **ActionSchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `generateFile?` | `boolean` |
| `scope` | [`ActionScope`](../wiki/@forestadmin.datasource-toolkit#actionscope-1) |
| `staticForm?` | `boolean` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:5](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L5)

___

### ActionScope

Ƭ **ActionScope**: ``"Single"`` \| ``"Bulk"`` \| ``"Global"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:3](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L3)

___

### AggregateResult

Ƭ **AggregateResult**<`S`, `N`\>: `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `group` | [`TPartialFlatRow`](../wiki/@forestadmin.datasource-toolkit#tpartialflatrow-1)<`S`, `N`\> |
| `value` | `unknown` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L12)

___

### AggregationOperation

Ƭ **AggregationOperation**: ``"Count"`` \| ``"Sum"`` \| ``"Avg"`` \| ``"Max"`` \| ``"Min"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:9](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L9)

___

### Aggregator

Ƭ **Aggregator**: ``"And"`` \| ``"Or"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:14](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L14)

___

### AsyncLeafReplacer

Ƭ **AsyncLeafReplacer**: `LeafHandler`<`Promise`<[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree) \| [`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)\>\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L24)

___

### Caller

Ƭ **Caller**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `email` | `string` |
| `firstName` | `string` |
| `id` | `number` |
| `lastName` | `string` |
| `renderingId` | `number` |
| `role` | `string` |
| `tags` | { `[key: string]`: `string`;  } |
| `team` | `string` |
| `timezone` | `string` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/caller.ts:1](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/caller.ts#L1)

___

### ChartDefinition

Ƭ **ChartDefinition**<`S`\>: (`context`: `AgentCustomizationContext`<`S`\>, `resultBuilder`: `ResultBuilder`) => `Promise`<`Chart`\> \| `Chart`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |

#### Type declaration

▸ (`context`, `resultBuilder`): `Promise`<`Chart`\> \| `Chart`

##### Parameters

| Name | Type |
| :------ | :------ |
| `context` | `AgentCustomizationContext`<`S`\> |
| `resultBuilder` | `ResultBuilder` |

##### Returns

`Promise`<`Chart`\> \| `Chart`

#### Defined in

[packages/datasource-toolkit/src/decorators/chart/types.ts:6](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/decorators/chart/types.ts#L6)

___

### CollectionSchema

Ƭ **CollectionSchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `actions` | { `[actionName: string]`: [`ActionSchema`](../wiki/@forestadmin.datasource-toolkit#actionschema-1);  } |
| `countable` | `boolean` |
| `fields` | { `[fieldName: string]`: [`FieldSchema`](../wiki/@forestadmin.datasource-toolkit#fieldschema-1);  } |
| `searchable` | `boolean` |
| `segments` | `string`[] |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:15](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L15)

___

### ColumnSchema

Ƭ **ColumnSchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `columnType` | [`ColumnType`](../wiki/@forestadmin.datasource-toolkit#columntype-3) |
| `defaultValue?` | `unknown` |
| `enumValues?` | `string`[] |
| `filterOperators?` | `Set`<[`Operator`](../wiki/@forestadmin.datasource-toolkit#operator-2)\> |
| `isPrimaryKey?` | `boolean` |
| `isReadOnly?` | `boolean` |
| `isSortable?` | `boolean` |
| `type` | ``"Column"`` |
| `validation?` | { `operator`: [`Operator`](../wiki/@forestadmin.datasource-toolkit#operator-2) ; `value?`: `unknown`  }[] |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:26](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L26)

___

### ColumnType

Ƭ **ColumnType**: [`PrimitiveTypes`](../wiki/@forestadmin.datasource-toolkit#primitivetypes-1) \| { `[key: string]`: [`ColumnType`](../wiki/@forestadmin.datasource-toolkit#columntype-3);  } \| [[`ColumnType`](../wiki/@forestadmin.datasource-toolkit#columntype-3)]

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:69](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L69)

___

### CompositeId

Ƭ **CompositeId**: (`number` \| `string`)[]

#### Defined in

[packages/datasource-toolkit/src/interfaces/record.ts:3](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/record.ts#L3)

___

### DataSourceFactory

Ƭ **DataSourceFactory**: (`logger`: [`Logger`](../wiki/@forestadmin.datasource-toolkit#logger-1)) => `Promise`<[`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource)\>

#### Type declaration

▸ (`logger`): `Promise`<[`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource)\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `logger` | [`Logger`](../wiki/@forestadmin.datasource-toolkit#logger-1) |

##### Returns

`Promise`<[`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource)\>

#### Defined in

[packages/datasource-toolkit/src/factory.ts:7](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/factory.ts#L7)

___

### DataSourceSchema

Ƭ **DataSourceSchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `charts` | `string`[] |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:11](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L11)

___

### DateOperation

Ƭ **DateOperation**: ``"Year"`` \| ``"Month"`` \| ``"Week"`` \| ``"Day"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:10](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L10)

___

### ErrorResult

Ƭ **ErrorResult**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `message` | `string` |
| `type` | ``"Error"`` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:46](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/action.ts#L46)

___

### FieldSchema

Ƭ **FieldSchema**: [`ColumnSchema`](../wiki/@forestadmin.datasource-toolkit#columnschema-1) \| [`RelationSchema`](../wiki/@forestadmin.datasource-toolkit#relationschema-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L24)

___

### FieldTypes

Ƭ **FieldTypes**: ``"Column"`` \| ``"ManyToOne"`` \| ``"OneToOne"`` \| ``"OneToMany"`` \| ``"ManyToMany"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:83](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L83)

___

### File

Ƭ **File**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `buffer` | `Buffer` |
| `charset?` | `string` |
| `mimeType` | `string` |
| `name` | `string` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:5](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/action.ts#L5)

___

### FileResult

Ƭ **FileResult**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `mimeType` | `string` |
| `name` | `string` |
| `stream` | `Readable` |
| `type` | ``"File"`` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:59](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/action.ts#L59)

___

### FilterComponents

Ƭ **FilterComponents**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `conditionTree?` | [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree) |
| `search?` | `string` |
| `searchExtended?` | `boolean` |
| `segment?` | `string` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:4](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L4)

___

### HookHandler

Ƭ **HookHandler**<`C`, `R`, `S`, `N`\>: (`context`: `C`) => `Promise`<`R`\> \| `R`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `C` | extends `HookContext`<`S`, `N`\> |
| `R` | `void` |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Type declaration

▸ (`context`): `Promise`<`R`\> \| `R`

##### Parameters

| Name | Type |
| :------ | :------ |
| `context` | `C` |

##### Returns

`Promise`<`R`\> \| `R`

#### Defined in

[packages/datasource-toolkit/src/decorators/hook/types.ts:9](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/decorators/hook/types.ts#L9)

___

### HookPosition

Ƭ **HookPosition**: `Extract`<keyof [`HooksContext`](../wiki/@forestadmin.datasource-toolkit#hookscontext-1), `string`\>

#### Defined in

[packages/datasource-toolkit/src/decorators/hook/types.ts:21](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/decorators/hook/types.ts#L21)

___

### HookType

Ƭ **HookType**<`P`\>: `Extract`<keyof [`HooksContext`](../wiki/@forestadmin.datasource-toolkit#hookscontext-1)[`P`], `string`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `P` | extends [`HookPosition`](../wiki/@forestadmin.datasource-toolkit#hookposition-1) = [`HookPosition`](../wiki/@forestadmin.datasource-toolkit#hookposition-1) |

#### Defined in

[packages/datasource-toolkit/src/decorators/hook/types.ts:16](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/decorators/hook/types.ts#L16)

___

### HooksContext

Ƭ **HooksContext**<`S`, `N`\>: `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `After` | { `Aggregate`: `HookAfterAggregateContext`<`S`, `N`\> ; `Create`: `HookAfterCreateContext`<`S`, `N`\> ; `Delete`: `HookAfterDeleteContext`<`S`, `N`\> ; `List`: `HookAfterListContext`<`S`, `N`\> ; `Update`: `HookAfterUpdateContext`<`S`, `N`\>  } |
| `After.Aggregate` | `HookAfterAggregateContext`<`S`, `N`\> |
| `After.Create` | `HookAfterCreateContext`<`S`, `N`\> |
| `After.Delete` | `HookAfterDeleteContext`<`S`, `N`\> |
| `After.List` | `HookAfterListContext`<`S`, `N`\> |
| `After.Update` | `HookAfterUpdateContext`<`S`, `N`\> |
| `Before` | { `Aggregate`: `HookBeforeAggregateContext`<`S`, `N`\> ; `Create`: `HookBeforeCreateContext`<`S`, `N`\> ; `Delete`: `HookBeforeDeleteContext`<`S`, `N`\> ; `List`: `HookBeforeListContext`<`S`, `N`\> ; `Update`: `HookBeforeUpdateContext`<`S`, `N`\>  } |
| `Before.Aggregate` | `HookBeforeAggregateContext`<`S`, `N`\> |
| `Before.Create` | `HookBeforeCreateContext`<`S`, `N`\> |
| `Before.Delete` | `HookBeforeDeleteContext`<`S`, `N`\> |
| `Before.List` | `HookBeforeListContext`<`S`, `N`\> |
| `Before.Update` | `HookBeforeUpdateContext`<`S`, `N`\> |

#### Defined in

[packages/datasource-toolkit/src/decorators/hook/types.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/decorators/hook/types.ts#L23)

___

### Json

Ƭ **Json**: `string` \| `number` \| `boolean` \| { `[x: string]`: [`Json`](../wiki/@forestadmin.datasource-toolkit#json-1);  } \| [`Json`](../wiki/@forestadmin.datasource-toolkit#json-1)[]

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:3](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/action.ts#L3)

___

### LeafCallback

Ƭ **LeafCallback**: `LeafHandler`<`void`\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:26](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L26)

___

### LeafReplacer

Ƭ **LeafReplacer**: `LeafHandler`<[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree) \| [`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L23)

___

### LeafTester

Ƭ **LeafTester**: `LeafHandler`<`boolean`\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:25](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L25)

___

### Logger

Ƭ **Logger**: (`level`: [`LoggerLevel`](../wiki/@forestadmin.datasource-toolkit#loggerlevel-1), `message`: `unknown`) => `void`

#### Type declaration

▸ (`level`, `message`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `level` | [`LoggerLevel`](../wiki/@forestadmin.datasource-toolkit#loggerlevel-1) |
| `message` | `unknown` |

##### Returns

`void`

#### Defined in

[packages/datasource-toolkit/src/factory.ts:5](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/factory.ts#L5)

___

### LoggerLevel

Ƭ **LoggerLevel**: ``"Debug"`` \| ``"Info"`` \| ``"Warn"`` \| ``"Error"``

Logger

#### Defined in

[packages/datasource-toolkit/src/factory.ts:4](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/factory.ts#L4)

___

### ManyToManySchema

Ƭ **ManyToManySchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `foreignCollection` | `string` |
| `foreignKey` | `string` |
| `foreignKeyTarget` | `string` |
| `originKey` | `string` |
| `originKeyTarget` | `string` |
| `throughCollection` | `string` |
| `type` | ``"ManyToMany"`` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:59](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L59)

___

### ManyToOneSchema

Ƭ **ManyToOneSchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `foreignCollection` | `string` |
| `foreignKey` | `string` |
| `foreignKeyTarget` | `string` |
| `type` | ``"ManyToOne"`` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:38](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L38)

___

### OneToManySchema

Ƭ **OneToManySchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `foreignCollection` | `string` |
| `originKey` | `string` |
| `originKeyTarget` | `string` |
| `type` | ``"OneToMany"`` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:45](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L45)

___

### OneToOneSchema

Ƭ **OneToOneSchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `foreignCollection` | `string` |
| `originKey` | `string` |
| `originKeyTarget` | `string` |
| `type` | ``"OneToOne"`` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:52](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L52)

___

### Operator

Ƭ **Operator**: typeof `allOperators`[`number`]

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/operators.ts:65](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/operators.ts#L65)

___

### OperatorDefinition

Ƭ **OperatorDefinition**<`S`, `N`, `C`\>: (`value`: [`TFieldType`](../wiki/@forestadmin.datasource-toolkit#tfieldtype-1)<`S`, `N`, `C`\>, `context`: [`CollectionCustomizationContext`](../wiki/@forestadmin.datasource-toolkit.CollectionCustomizationContext)<`S`, `N`\>) => `Promise`<[`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>\> \| [`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |
| `C` | extends [`TColumnName`](../wiki/@forestadmin.datasource-toolkit#tcolumnname-1)<`S`, `N`\> = [`TColumnName`](../wiki/@forestadmin.datasource-toolkit#tcolumnname-1)<`S`, `N`\> |

#### Type declaration

▸ (`value`, `context`): `Promise`<[`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>\> \| [`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`TFieldType`](../wiki/@forestadmin.datasource-toolkit#tfieldtype-1)<`S`, `N`, `C`\> |
| `context` | [`CollectionCustomizationContext`](../wiki/@forestadmin.datasource-toolkit.CollectionCustomizationContext)<`S`, `N`\> |

##### Returns

`Promise`<[`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>\> \| [`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>

#### Defined in

[packages/datasource-toolkit/src/decorators/operators-emulate/types.ts:5](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/decorators/operators-emulate/types.ts#L5)

___

### PaginatedFilterComponents

Ƭ **PaginatedFilterComponents**: [`FilterComponents`](../wiki/@forestadmin.datasource-toolkit#filtercomponents-1) & { `page?`: [`Page`](../wiki/@forestadmin.datasource-toolkit.Page) ; `sort?`: [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)  }

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:6](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L6)

___

### PlainConditionTree

Ƭ **PlainConditionTree**<`S`, `N`\>: [`PlainConditionTreeBranch`](../wiki/@forestadmin.datasource-toolkit#plainconditiontreebranch-1)<`S`, `N`\> \| [`PlainConditionTreeLeaf`](../wiki/@forestadmin.datasource-toolkit#plainconditiontreeleaf-1)<`S`, `N`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts:14](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/base.ts#L14)

___

### PlainConditionTreeBranch

Ƭ **PlainConditionTreeBranch**<`S`, `N`\>: `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `aggregator` | [`Aggregator`](../wiki/@forestadmin.datasource-toolkit#aggregator-2) |
| `conditions` | ([`PlainConditionTreeBranch`](../wiki/@forestadmin.datasource-toolkit#plainconditiontreebranch-1)<`S`, `N`\> \| [`PlainConditionTreeLeaf`](../wiki/@forestadmin.datasource-toolkit#plainconditiontreeleaf-1)<`S`, `N`\>)[] |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:16](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L16)

___

### PlainConditionTreeLeaf

Ƭ **PlainConditionTreeLeaf**<`S`, `N`\>: `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `field` | [`TFieldName`](../wiki/@forestadmin.datasource-toolkit#tfieldname-1)<`S`, `N`\> |
| `operator` | [`Operator`](../wiki/@forestadmin.datasource-toolkit#operator-2) |
| `value?` | `unknown` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:13](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L13)

___

### PlainFilter

Ƭ **PlainFilter**<`S`, `N`\>: `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `conditionTree?` | [`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\> |
| `search?` | `string` |
| `searchExtended?` | `boolean` |
| `segment?` | `string` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:11](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L11)

___

### PlainPaginatedFilter

Ƭ **PlainPaginatedFilter**<`S`, `N`\>: [`PlainFilter`](../wiki/@forestadmin.datasource-toolkit#plainfilter-1)<`S`, `N`\> & { `page?`: `PlainPage` ; `sort?`: [`PlainSortClause`](../wiki/@forestadmin.datasource-toolkit#plainsortclause-1)<`S`, `N`\>[]  }

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:11](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L11)

___

### PlainSortClause

Ƭ **PlainSortClause**<`S`, `N`\>: `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `ascending` | `boolean` |
| `field` | [`TFieldName`](../wiki/@forestadmin.datasource-toolkit#tfieldname-1)<`S`, `N`\> |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/sort/index.ts:6](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/query/sort/index.ts#L6)

___

### PrimitiveTypes

Ƭ **PrimitiveTypes**: ``"Boolean"`` \| ``"Date"`` \| ``"Dateonly"`` \| ``"Enum"`` \| ``"Json"`` \| ``"Number"`` \| ``"Point"`` \| ``"String"`` \| ``"Timeonly"`` \| ``"Uuid"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:71](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L71)

___

### RecordData

Ƭ **RecordData**: `Object`

#### Index signature

▪ [field: `string`]: `any`

#### Defined in

[packages/datasource-toolkit/src/interfaces/record.ts:2](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/record.ts#L2)

___

### RedirectResult

Ƭ **RedirectResult**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `path` | `string` |
| `type` | ``"Redirect"`` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:66](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/action.ts#L66)

___

### RelationDefinition

Ƭ **RelationDefinition**: `PartialBy`<[`ManyToOneSchema`](../wiki/@forestadmin.datasource-toolkit#manytooneschema-1), ``"foreignKeyTarget"``\> \| `PartialBy`<[`OneToManySchema`](../wiki/@forestadmin.datasource-toolkit#onetomanyschema-1) \| [`OneToOneSchema`](../wiki/@forestadmin.datasource-toolkit#onetooneschema-1), ``"originKeyTarget"``\> \| `PartialBy`<[`ManyToManySchema`](../wiki/@forestadmin.datasource-toolkit#manytomanyschema-1), ``"foreignKeyTarget"`` \| ``"originKeyTarget"``\>

#### Defined in

[packages/datasource-toolkit/src/decorators/relation/types.ts:10](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/decorators/relation/types.ts#L10)

___

### RelationSchema

Ƭ **RelationSchema**: [`ManyToOneSchema`](../wiki/@forestadmin.datasource-toolkit#manytooneschema-1) \| [`OneToManySchema`](../wiki/@forestadmin.datasource-toolkit#onetomanyschema-1) \| [`OneToOneSchema`](../wiki/@forestadmin.datasource-toolkit#onetooneschema-1) \| [`ManyToManySchema`](../wiki/@forestadmin.datasource-toolkit#manytomanyschema-1)

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/schema.ts#L23)

___

### SearchDefinition

Ƭ **SearchDefinition**<`S`, `N`\>: (`value`: `string`, `extended`: `boolean`, `context`: [`CollectionCustomizationContext`](../wiki/@forestadmin.datasource-toolkit.CollectionCustomizationContext)<`S`, `N`\>) => `Promise`<[`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>\> \| [`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Type declaration

▸ (`value`, `extended`, `context`): `Promise`<[`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>\> \| [`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `string` |
| `extended` | `boolean` |
| `context` | [`CollectionCustomizationContext`](../wiki/@forestadmin.datasource-toolkit.CollectionCustomizationContext)<`S`, `N`\> |

##### Returns

`Promise`<[`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>\> \| [`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>

#### Defined in

[packages/datasource-toolkit/src/decorators/search/types.ts:5](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/decorators/search/types.ts#L5)

___

### SegmentDefinition

Ƭ **SegmentDefinition**<`S`, `N`\>: (`context`: [`CollectionCustomizationContext`](../wiki/@forestadmin.datasource-toolkit.CollectionCustomizationContext)<`S`, `N`\>) => `Promise`<[`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>\> \| [`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\> \| [`PlainConditionTree`](../wiki/@forestadmin.datasource-toolkit#plainconditiontree-1)<`S`, `N`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Defined in

[packages/datasource-toolkit/src/decorators/segment/types.ts:5](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/decorators/segment/types.ts#L5)

___

### SuccessResult

Ƭ **SuccessResult**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `format` | ``"html"`` \| ``"text"`` |
| `invalidated` | `Set`<`string`\> |
| `message` | `string` |
| `type` | ``"Success"`` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:39](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/action.ts#L39)

___

### TCollectionName

Ƭ **TCollectionName**<`S`\>: `Extract`<keyof `S`, `string`\>

Collection name

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |

#### Defined in

[packages/datasource-toolkit/src/interfaces/templates.ts:15](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/templates.ts#L15)

___

### TColumnName

Ƭ **TColumnName**<`S`, `N`\>: `Extract`<keyof `S`[`N`][``"plain"``], `string`\>

Column name (no relations)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Defined in

[packages/datasource-toolkit/src/interfaces/templates.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/templates.ts#L18)

___

### TFieldName

Ƭ **TFieldName**<`S`, `N`\>: `Extract`<keyof `S`[`N`][``"plain"``] \| keyof `S`[`N`][``"flat"``], `string`\>

Field name (with relations)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Defined in

[packages/datasource-toolkit/src/interfaces/templates.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/templates.ts#L24)

___

### TFieldType

Ƭ **TFieldType**<`S`, `N`, `C`\>: `S`[`N`][``"plain"``] & `S`[`N`][``"flat"``][`C`]

Type of a given field

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |
| `C` | extends [`TFieldName`](../wiki/@forestadmin.datasource-toolkit#tfieldname-1)<`S`, `N`\> = [`TFieldName`](../wiki/@forestadmin.datasource-toolkit#tfieldname-1)<`S`, `N`\> |

#### Defined in

[packages/datasource-toolkit/src/interfaces/templates.ts:30](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/templates.ts#L30)

___

### TPartialFlatRow

Ƭ **TPartialFlatRow**<`S`, `N`\>: `RecursivePartial`<`S`[`N`][``"plain"``] & `S`[`N`][``"flat"``]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Defined in

[packages/datasource-toolkit/src/interfaces/templates.ts:60](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/templates.ts#L60)

___

### TPartialRow

Ƭ **TPartialRow**<`S`, `N`\>: `RecursivePartial`<[`TRow`](../wiki/@forestadmin.datasource-toolkit#trow-1)<`S`, `N`\>\>

Row type with columns and relationships (all optional)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Defined in

[packages/datasource-toolkit/src/interfaces/templates.ts:55](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/templates.ts#L55)

___

### TPartialSimpleRow

Ƭ **TPartialSimpleRow**<`S`, `N`\>: `RecursivePartial`<[`TSimpleRow`](../wiki/@forestadmin.datasource-toolkit#tsimplerow-1)<`S`, `N`\>\>

Row type only with columns (all optional)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Defined in

[packages/datasource-toolkit/src/interfaces/templates.ts:43](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/templates.ts#L43)

___

### TRow

Ƭ **TRow**<`S`, `N`\>: `S`[`N`][``"plain"``] & `S`[`N`][``"nested"``]

Row type with columns and relationships (all required)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Defined in

[packages/datasource-toolkit/src/interfaces/templates.ts:49](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/templates.ts#L49)

___

### TSchema

Ƭ **TSchema**: `Record`<`string`, { `flat`: [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) ; `nested`: [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1) ; `plain`: [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)  }\>

Global schema which is generated by agent

#### Defined in

[packages/datasource-toolkit/src/interfaces/templates.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/templates.ts#L12)

___

### TSimpleRow

Ƭ **TSimpleRow**<`S`, `N`\>: `S`[`N`][``"plain"``]

Row type only with columns (all required)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |

#### Defined in

[packages/datasource-toolkit/src/interfaces/templates.ts:37](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/templates.ts#L37)

___

### WebHookResult

Ƭ **WebHookResult**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `body` | `unknown` |
| `headers` | { `[key: string]`: `string`;  } |
| `method` | ``"GET"`` \| ``"POST"`` |
| `type` | ``"Webhook"`` |
| `url` | `string` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:51](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/interfaces/action.ts#L51)

___

### WriteDefinition

Ƭ **WriteDefinition**<`S`, `N`, `C`\>: (`value`: [`TFieldType`](../wiki/@forestadmin.datasource-toolkit#tfieldtype-1)<`S`, `N`, `C`\>, `context`: `WriteCustomizationContext`<`S`, `N`\>) => `Promise`<[`TPartialRow`](../wiki/@forestadmin.datasource-toolkit#tpartialrow-1)<`S`, `N`\> \| `void`\> \| [`TPartialRow`](../wiki/@forestadmin.datasource-toolkit#tpartialrow-1)<`S`, `N`\> \| `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) = [`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1) |
| `N` | extends [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> = [`TCollectionName`](../wiki/@forestadmin.datasource-toolkit#tcollectionname-1)<`S`\> |
| `C` | extends [`TFieldName`](../wiki/@forestadmin.datasource-toolkit#tfieldname-1)<`S`, `N`\> = [`TFieldName`](../wiki/@forestadmin.datasource-toolkit#tfieldname-1)<`S`, `N`\> |

#### Type declaration

▸ (`value`, `context`): `Promise`<[`TPartialRow`](../wiki/@forestadmin.datasource-toolkit#tpartialrow-1)<`S`, `N`\> \| `void`\> \| [`TPartialRow`](../wiki/@forestadmin.datasource-toolkit#tpartialrow-1)<`S`, `N`\> \| `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | [`TFieldType`](../wiki/@forestadmin.datasource-toolkit#tfieldtype-1)<`S`, `N`, `C`\> |
| `context` | `WriteCustomizationContext`<`S`, `N`\> |

##### Returns

`Promise`<[`TPartialRow`](../wiki/@forestadmin.datasource-toolkit#tpartialrow-1)<`S`, `N`\> \| `void`\> \| [`TPartialRow`](../wiki/@forestadmin.datasource-toolkit#tpartialrow-1)<`S`, `N`\> \| `void`

#### Defined in

[packages/datasource-toolkit/src/decorators/write/types.ts:10](https://github.com/ForestAdmin/agent-nodejs/blob/6103fc4/packages/datasource-toolkit/src/decorators/write/types.ts#L10)
