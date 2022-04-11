# Module: @forestadmin/datasource-toolkit

## Table of contents

### Classes

- [ActionCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.ActionCollectionDecorator)
- [Aggregation](../wiki/@forestadmin.datasource-toolkit.Aggregation)
- [BaseCollection](../wiki/@forestadmin.datasource-toolkit.BaseCollection)
- [BaseDataSource](../wiki/@forestadmin.datasource-toolkit.BaseDataSource)
- [CollectionUtils](../wiki/@forestadmin.datasource-toolkit.CollectionUtils)
- [ComputedCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.ComputedCollectionDecorator)
- [ConditionTree](../wiki/@forestadmin.datasource-toolkit.ConditionTree)
- [ConditionTreeBranch](../wiki/@forestadmin.datasource-toolkit.ConditionTreeBranch)
- [ConditionTreeFactory](../wiki/@forestadmin.datasource-toolkit.ConditionTreeFactory)
- [ConditionTreeLeaf](../wiki/@forestadmin.datasource-toolkit.ConditionTreeLeaf)
- [ConditionTreeValidator](../wiki/@forestadmin.datasource-toolkit.ConditionTreeValidator)
- [DataSourceDecorator](../wiki/@forestadmin.datasource-toolkit.DataSourceDecorator)
- [FieldValidator](../wiki/@forestadmin.datasource-toolkit.FieldValidator)
- [Filter](../wiki/@forestadmin.datasource-toolkit.Filter)
- [FilterFactory](../wiki/@forestadmin.datasource-toolkit.FilterFactory)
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
- [RenameCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.RenameCollectionDecorator)
- [SchemaUtils](../wiki/@forestadmin.datasource-toolkit.SchemaUtils)
- [SearchCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.SearchCollectionDecorator)
- [SegmentCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.SegmentCollectionDecorator)
- [Sort](../wiki/@forestadmin.datasource-toolkit.Sort)
- [SortEmulateCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.SortEmulateCollectionDecorator)
- [SortFactory](../wiki/@forestadmin.datasource-toolkit.SortFactory)
- [SortValidator](../wiki/@forestadmin.datasource-toolkit.SortValidator)
- [ValidationError](../wiki/@forestadmin.datasource-toolkit.ValidationError)
- [WriteCollectionDecorator](../wiki/@forestadmin.datasource-toolkit.WriteCollectionDecorator)

### Interfaces

- [ActionField](../wiki/@forestadmin.datasource-toolkit.ActionField)
- [AggregationGroup](../wiki/@forestadmin.datasource-toolkit.AggregationGroup)
- [Collection](../wiki/@forestadmin.datasource-toolkit.Collection)
- [ComputedDefinition](../wiki/@forestadmin.datasource-toolkit.ComputedDefinition)
- [DataSource](../wiki/@forestadmin.datasource-toolkit.DataSource)
- [ProxyDefinition](../wiki/@forestadmin.datasource-toolkit.ProxyDefinition)

### Type aliases

- [ActionDefinition](../wiki/@forestadmin.datasource-toolkit#actiondefinition)
- [ActionFieldType](../wiki/@forestadmin.datasource-toolkit#actionfieldtype)
- [ActionResult](../wiki/@forestadmin.datasource-toolkit#actionresult)
- [ActionSchema](../wiki/@forestadmin.datasource-toolkit#actionschema)
- [ActionScope](../wiki/@forestadmin.datasource-toolkit#actionscope)
- [AggregateResult](../wiki/@forestadmin.datasource-toolkit#aggregateresult)
- [AggregationOperation](../wiki/@forestadmin.datasource-toolkit#aggregationoperation)
- [Aggregator](../wiki/@forestadmin.datasource-toolkit#aggregator)
- [AsyncLeafReplacer](../wiki/@forestadmin.datasource-toolkit#asyncleafreplacer)
- [BranchComponents](../wiki/@forestadmin.datasource-toolkit#branchcomponents)
- [CollectionSchema](../wiki/@forestadmin.datasource-toolkit#collectionschema)
- [ColumnSchema](../wiki/@forestadmin.datasource-toolkit#columnschema)
- [ColumnType](../wiki/@forestadmin.datasource-toolkit#columntype)
- [CompositeId](../wiki/@forestadmin.datasource-toolkit#compositeid)
- [ComputedContext](../wiki/@forestadmin.datasource-toolkit#computedcontext)
- [DataSourceSchema](../wiki/@forestadmin.datasource-toolkit#datasourceschema)
- [DateOperation](../wiki/@forestadmin.datasource-toolkit#dateoperation)
- [ErrorResult](../wiki/@forestadmin.datasource-toolkit#errorresult)
- [FieldSchema](../wiki/@forestadmin.datasource-toolkit#fieldschema)
- [FieldTypes](../wiki/@forestadmin.datasource-toolkit#fieldtypes)
- [File](../wiki/@forestadmin.datasource-toolkit#file)
- [FileResult](../wiki/@forestadmin.datasource-toolkit#fileresult)
- [FilterComponents](../wiki/@forestadmin.datasource-toolkit#filtercomponents)
- [Json](../wiki/@forestadmin.datasource-toolkit#json)
- [LeafCallback](../wiki/@forestadmin.datasource-toolkit#leafcallback)
- [LeafComponents](../wiki/@forestadmin.datasource-toolkit#leafcomponents)
- [LeafReplacer](../wiki/@forestadmin.datasource-toolkit#leafreplacer)
- [LeafTester](../wiki/@forestadmin.datasource-toolkit#leaftester)
- [ManyToManySchema](../wiki/@forestadmin.datasource-toolkit#manytomanyschema)
- [ManyToOneSchema](../wiki/@forestadmin.datasource-toolkit#manytooneschema)
- [OneToManySchema](../wiki/@forestadmin.datasource-toolkit#onetomanyschema)
- [OneToOneSchema](../wiki/@forestadmin.datasource-toolkit#onetooneschema)
- [Operator](../wiki/@forestadmin.datasource-toolkit#operator)
- [OperatorReplacer](../wiki/@forestadmin.datasource-toolkit#operatorreplacer)
- [PaginatedFilterComponents](../wiki/@forestadmin.datasource-toolkit#paginatedfiltercomponents)
- [PartialRelationSchema](../wiki/@forestadmin.datasource-toolkit#partialrelationschema)
- [PrimitiveTypes](../wiki/@forestadmin.datasource-toolkit#primitivetypes)
- [RecordData](../wiki/@forestadmin.datasource-toolkit#recorddata)
- [RedirectResult](../wiki/@forestadmin.datasource-toolkit#redirectresult)
- [RelationSchema](../wiki/@forestadmin.datasource-toolkit#relationschema)
- [SegmentDefinition](../wiki/@forestadmin.datasource-toolkit#segmentdefinition)
- [SortClause](../wiki/@forestadmin.datasource-toolkit#sortclause)
- [SuccessResult](../wiki/@forestadmin.datasource-toolkit#successresult)
- [WebHookResult](../wiki/@forestadmin.datasource-toolkit#webhookresult)
- [WriteDefinition](../wiki/@forestadmin.datasource-toolkit#writedefinition)

## Type aliases

### ActionDefinition

Ƭ **ActionDefinition**: `ActionSingle` \| `ActionBulk` \| `ActionGlobal`

#### Defined in

[packages/datasource-toolkit/src/decorators/actions/types/actions.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/decorators/actions/types/actions.ts#L22)

___

### ActionFieldType

Ƭ **ActionFieldType**: ``"Boolean"`` \| ``"Collection"`` \| ``"Date"`` \| ``"Dateonly"`` \| ``"Enum"`` \| ``"File"`` \| ``"Json"`` \| ``"Number"`` \| ``"String"`` \| ``"EnumList"`` \| ``"FileList"`` \| ``"NumberList"`` \| ``"StringList"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/action.ts#L24)

___

### ActionResult

Ƭ **ActionResult**: [`SuccessResult`](../wiki/@forestadmin.datasource-toolkit#successresult) \| [`ErrorResult`](../wiki/@forestadmin.datasource-toolkit#errorresult) \| [`WebHookResult`](../wiki/@forestadmin.datasource-toolkit#webhookresult) \| [`FileResult`](../wiki/@forestadmin.datasource-toolkit#fileresult) \| [`RedirectResult`](../wiki/@forestadmin.datasource-toolkit#redirectresult)

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:71](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/action.ts#L71)

___

### ActionSchema

Ƭ **ActionSchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `generateFile?` | `boolean` |
| `scope` | [`ActionScope`](../wiki/@forestadmin.datasource-toolkit#actionscope) |
| `staticForm?` | `boolean` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:5](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L5)

___

### ActionScope

Ƭ **ActionScope**: ``"Single"`` \| ``"Bulk"`` \| ``"Global"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:3](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L3)

___

### AggregateResult

Ƭ **AggregateResult**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `group` | { `[field: string]`: `unknown`;  } |
| `value` | `unknown` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:11](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L11)

___

### AggregationOperation

Ƭ **AggregationOperation**: ``"Count"`` \| ``"Sum"`` \| ``"Avg"`` \| ``"Max"`` \| ``"Min"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:8](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L8)

___

### Aggregator

Ƭ **Aggregator**: ``"And"`` \| ``"Or"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:7](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L7)

___

### AsyncLeafReplacer

Ƭ **AsyncLeafReplacer**: `LeafHandler`<`Promise`<[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree) \| [`LeafComponents`](../wiki/@forestadmin.datasource-toolkit#leafcomponents)\>\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:15](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L15)

___

### BranchComponents

Ƭ **BranchComponents**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `aggregator` | [`Aggregator`](../wiki/@forestadmin.datasource-toolkit#aggregator) |
| `conditions` | ([`BranchComponents`](../wiki/@forestadmin.datasource-toolkit#branchcomponents) \| [`LeafComponents`](../wiki/@forestadmin.datasource-toolkit#leafcomponents))[] |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts:9](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/branch.ts#L9)

___

### CollectionSchema

Ƭ **CollectionSchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `actions` | { `[actionName: string]`: [`ActionSchema`](../wiki/@forestadmin.datasource-toolkit#actionschema);  } |
| `fields` | { `[fieldName: string]`: [`FieldSchema`](../wiki/@forestadmin.datasource-toolkit#fieldschema);  } |
| `searchable` | `boolean` |
| `segments` | `string`[] |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:11](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L11)

___

### ColumnSchema

Ƭ **ColumnSchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `columnType` | [`ColumnType`](../wiki/@forestadmin.datasource-toolkit#columntype) |
| `defaultValue?` | `unknown` |
| `enumValues?` | `string`[] |
| `filterOperators?` | `Set`<[`Operator`](../wiki/@forestadmin.datasource-toolkit#operator)\> |
| `isPrimaryKey?` | `boolean` |
| `isReadOnly?` | `boolean` |
| `isSortable?` | `boolean` |
| `type` | ``"Column"`` |
| `validation?` | { `operator`: [`Operator`](../wiki/@forestadmin.datasource-toolkit#operator) ; `value?`: `unknown`  }[] |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:25](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L25)

___

### ColumnType

Ƭ **ColumnType**: [`PrimitiveTypes`](../wiki/@forestadmin.datasource-toolkit#primitivetypes) \| { `[key: string]`: [`ColumnType`](../wiki/@forestadmin.datasource-toolkit#columntype);  } \| [[`ColumnType`](../wiki/@forestadmin.datasource-toolkit#columntype)]

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:69](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L69)

___

### CompositeId

Ƭ **CompositeId**: (`number` \| `string`)[]

#### Defined in

[packages/datasource-toolkit/src/interfaces/record.ts:1](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/record.ts#L1)

___

### ComputedContext

Ƭ **ComputedContext**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `dataSource` | [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource) |

#### Defined in

[packages/datasource-toolkit/src/decorators/computed/types.ts:6](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/decorators/computed/types.ts#L6)

___

### DataSourceSchema

Ƭ **DataSourceSchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `collections` | { `[name: string]`: [`CollectionSchema`](../wiki/@forestadmin.datasource-toolkit#collectionschema);  } |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L18)

___

### DateOperation

Ƭ **DateOperation**: ``"Year"`` \| ``"Month"`` \| ``"Week"`` \| ``"Day"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/aggregation.ts:9](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/aggregation.ts#L9)

___

### ErrorResult

Ƭ **ErrorResult**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `message` | `string` |
| `type` | ``"Error"`` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:46](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/action.ts#L46)

___

### FieldSchema

Ƭ **FieldSchema**: [`ColumnSchema`](../wiki/@forestadmin.datasource-toolkit#columnschema) \| [`RelationSchema`](../wiki/@forestadmin.datasource-toolkit#relationschema)

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:23](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L23)

___

### FieldTypes

Ƭ **FieldTypes**: ``"Column"`` \| ``"ManyToOne"`` \| ``"OneToOne"`` \| ``"OneToMany"`` \| ``"ManyToMany"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:83](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L83)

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

[packages/datasource-toolkit/src/interfaces/action.ts:5](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/action.ts#L5)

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

[packages/datasource-toolkit/src/interfaces/action.ts:59](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/action.ts#L59)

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
| `timezone?` | `string` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts:3](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/filter/unpaginated.ts#L3)

___

### Json

Ƭ **Json**: `string` \| `number` \| `boolean` \| { `[x: string]`: [`Json`](../wiki/@forestadmin.datasource-toolkit#json);  } \| [`Json`](../wiki/@forestadmin.datasource-toolkit#json)[]

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:3](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/action.ts#L3)

___

### LeafCallback

Ƭ **LeafCallback**: `LeafHandler`<`void`\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:17](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L17)

___

### LeafComponents

Ƭ **LeafComponents**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `field` | `string` |
| `operator` | [`Operator`](../wiki/@forestadmin.datasource-toolkit#operator) |
| `value?` | `unknown` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:18](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L18)

___

### LeafReplacer

Ƭ **LeafReplacer**: `LeafHandler`<[`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree) \| [`LeafComponents`](../wiki/@forestadmin.datasource-toolkit#leafcomponents)\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:14](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L14)

___

### LeafTester

Ƭ **LeafTester**: `LeafHandler`<`boolean`\>

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts:16](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/leaf.ts#L16)

___

### ManyToManySchema

Ƭ **ManyToManySchema**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `foreignCollection` | `string` |
| `foreignKey` | `string` |
| `foreignKeyTarget` | `string` |
| `foreignRelation?` | `string` |
| `originKey` | `string` |
| `originKeyTarget` | `string` |
| `throughCollection` | `string` |
| `type` | ``"ManyToMany"`` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:58](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L58)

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

[packages/datasource-toolkit/src/interfaces/schema.ts:37](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L37)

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

[packages/datasource-toolkit/src/interfaces/schema.ts:44](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L44)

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

[packages/datasource-toolkit/src/interfaces/schema.ts:51](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L51)

___

### Operator

Ƭ **Operator**: typeof `allOperators`[`number`]

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/operators.ts:61](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/condition-tree/nodes/operators.ts#L61)

___

### OperatorReplacer

Ƭ **OperatorReplacer**: `ValueOrHandler`<{ `dataSource`: [`DataSource`](../wiki/@forestadmin.datasource-toolkit.DataSource) ; `value`: `unknown`  }, [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)\>

#### Defined in

[packages/datasource-toolkit/src/decorators/operators-emulate/types.ts:5](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/decorators/operators-emulate/types.ts#L5)

___

### PaginatedFilterComponents

Ƭ **PaginatedFilterComponents**: [`FilterComponents`](../wiki/@forestadmin.datasource-toolkit#filtercomponents) & { `page?`: [`Page`](../wiki/@forestadmin.datasource-toolkit.Page) ; `sort?`: [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)  }

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts:5](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/filter/paginated.ts#L5)

___

### PartialRelationSchema

Ƭ **PartialRelationSchema**: `PartialBy`<[`ManyToOneSchema`](../wiki/@forestadmin.datasource-toolkit#manytooneschema), ``"foreignKeyTarget"``\> \| `PartialBy`<[`OneToManySchema`](../wiki/@forestadmin.datasource-toolkit#onetomanyschema) \| [`OneToOneSchema`](../wiki/@forestadmin.datasource-toolkit#onetooneschema), ``"originKeyTarget"``\> \| `PartialBy`<[`ManyToManySchema`](../wiki/@forestadmin.datasource-toolkit#manytomanyschema), ``"foreignKeyTarget"`` \| ``"originKeyTarget"``\>

#### Defined in

[packages/datasource-toolkit/src/decorators/relation/types.ts:10](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/decorators/relation/types.ts#L10)

___

### PrimitiveTypes

Ƭ **PrimitiveTypes**: ``"Boolean"`` \| ``"Date"`` \| ``"Dateonly"`` \| ``"Enum"`` \| ``"Json"`` \| ``"Number"`` \| ``"Point"`` \| ``"String"`` \| ``"Timeonly"`` \| ``"Uuid"``

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:71](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L71)

___

### RecordData

Ƭ **RecordData**: `Object`

#### Index signature

▪ [field: `string`]: `unknown`

#### Defined in

[packages/datasource-toolkit/src/interfaces/record.ts:2](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/record.ts#L2)

___

### RedirectResult

Ƭ **RedirectResult**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `path` | `string` |
| `type` | ``"Redirect"`` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/action.ts:66](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/action.ts#L66)

___

### RelationSchema

Ƭ **RelationSchema**: [`ManyToOneSchema`](../wiki/@forestadmin.datasource-toolkit#manytooneschema) \| [`OneToManySchema`](../wiki/@forestadmin.datasource-toolkit#onetomanyschema) \| [`OneToOneSchema`](../wiki/@forestadmin.datasource-toolkit#onetooneschema) \| [`ManyToManySchema`](../wiki/@forestadmin.datasource-toolkit#manytomanyschema)

#### Defined in

[packages/datasource-toolkit/src/interfaces/schema.ts:22](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/schema.ts#L22)

___

### SegmentDefinition

Ƭ **SegmentDefinition**: `ValueOrHandler`<`SegmentContext`, [`ConditionTree`](../wiki/@forestadmin.datasource-toolkit.ConditionTree)\>

#### Defined in

[packages/datasource-toolkit/src/decorators/segment/types.ts:10](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/decorators/segment/types.ts#L10)

___

### SortClause

Ƭ **SortClause**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `ascending` | `boolean` |
| `field` | `string` |

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/sort/index.ts:5](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/query/sort/index.ts#L5)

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

[packages/datasource-toolkit/src/interfaces/action.ts:39](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/action.ts#L39)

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

[packages/datasource-toolkit/src/interfaces/action.ts:51](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/interfaces/action.ts#L51)

___

### WriteDefinition

Ƭ **WriteDefinition**: `ValueOrHandler`<`WriteContext`, [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata) \| `void`\>

#### Defined in

[packages/datasource-toolkit/src/decorators/write/types.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/66a35da/packages/datasource-toolkit/src/decorators/write/types.ts#L12)
