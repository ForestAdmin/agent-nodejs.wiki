# Class: default

[@forestadmin/agent](../wiki/@forestadmin.agent).default

Allow to create a new Forest Admin agent from scratch.
Builds the application by composing and configuring all the collection decorators.

**`example`**
Minimal code to add a datasource
```
new AgentBuilder(options)
 .addDatasource(new SomeDatasource())
 .start();
```

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.agent.default#constructor)

### Properties

- [action](../wiki/@forestadmin.agent.default#action)
- [compositeDatasource](../wiki/@forestadmin.agent.default#compositedatasource)
- [earlyComputed](../wiki/@forestadmin.agent.default#earlycomputed)
- [earlyOpEmulate](../wiki/@forestadmin.agent.default#earlyopemulate)
- [earlyOpReplace](../wiki/@forestadmin.agent.default#earlyopreplace)
- [forestAdminHttpDriver](../wiki/@forestadmin.agent.default#forestadminhttpdriver)
- [jointure](../wiki/@forestadmin.agent.default#jointure)
- [lateComputed](../wiki/@forestadmin.agent.default#latecomputed)
- [lateOpEmulate](../wiki/@forestadmin.agent.default#lateopemulate)
- [lateOpReplace](../wiki/@forestadmin.agent.default#lateopreplace)
- [publication](../wiki/@forestadmin.agent.default#publication)
- [rename](../wiki/@forestadmin.agent.default#rename)
- [search](../wiki/@forestadmin.agent.default#search)
- [segment](../wiki/@forestadmin.agent.default#segment)
- [sortEmulate](../wiki/@forestadmin.agent.default#sortemulate)
- [write](../wiki/@forestadmin.agent.default#write)

### Accessors

- [httpCallback](../wiki/@forestadmin.agent.default#httpcallback)

### Methods

- [addDatasource](../wiki/@forestadmin.agent.default#adddatasource)
- [customizeCollection](../wiki/@forestadmin.agent.default#customizecollection)
- [start](../wiki/@forestadmin.agent.default#start)
- [stop](../wiki/@forestadmin.agent.default#stop)

## Constructors

### constructor

• **new default**(`options`)

Create a new Agent Builder.
If any options are missing, the default will be applied:
```
 clientId: null,
 forestServerUrl: 'https://api.forestadmin.com',
 logger: (level, data) => console.error(OptionsUtils.loggerPrefix[level], data),
 prefix: '/forest',
 schemaPath: '.forestadmin-schema.json',
 permissionsCacheDurationInSeconds: 15 * 60,
```

**`example`**
```
new AgentBuilder(options)
 .addDatasource(new Datasource())
 .start();
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`AgentOptions`](../wiki/@forestadmin.agent#agentoptions) | options |

#### Defined in

[packages/agent/src/builder/agent.ts:93](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L93)

## Properties

### action

• **action**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:51](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L51)

___

### compositeDatasource

• **compositeDatasource**: `default`<`Collection`\>

#### Defined in

[packages/agent/src/builder/agent.ts:36](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L36)

___

### earlyComputed

• **earlyComputed**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:38](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L38)

___

### earlyOpEmulate

• **earlyOpEmulate**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:39](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L39)

___

### earlyOpReplace

• **earlyOpReplace**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:40](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L40)

___

### forestAdminHttpDriver

• **forestAdminHttpDriver**: `default`

#### Defined in

[packages/agent/src/builder/agent.ts:59](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L59)

___

### jointure

• **jointure**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:42](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L42)

___

### lateComputed

• **lateComputed**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:44](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L44)

___

### lateOpEmulate

• **lateOpEmulate**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:45](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L45)

___

### lateOpReplace

• **lateOpReplace**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:46](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L46)

___

### publication

• **publication**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:55](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L55)

___

### rename

• **rename**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:54](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L54)

___

### search

• **search**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:52](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L52)

___

### segment

• **segment**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:50](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L50)

___

### sortEmulate

• **sortEmulate**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:48](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L48)

___

### write

• **write**: `default`<`default`\>

#### Defined in

[packages/agent/src/builder/agent.ts:57](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L57)

## Accessors

### httpCallback

• `get` **httpCallback**(): `HttpCallback`

Native nodejs HttpCallback object

**`example`**
```
import http from 'http';
...
const server = http.createServer(agent.httpCallback);
```

#### Returns

`HttpCallback`

#### Defined in

[packages/agent/src/builder/agent.ts:70](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L70)

## Methods

### addDatasource

▸ **addDatasource**(`datasource`): [`default`](../wiki/@forestadmin.agent.default)

Add a datasource

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `datasource` | `DataSource` | the datasource to add |

#### Returns

[`default`](../wiki/@forestadmin.agent.default)

#### Defined in

[packages/agent/src/builder/agent.ts:123](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L123)

___

### customizeCollection

▸ **customizeCollection**(`name`, `handle`): [`default`](../wiki/@forestadmin.agent.default)

Allow to interact with a decorated collection

**`example`**
```
.customizeCollection('books', books => books.renameField('xx', 'yy'))
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | the name of the collection to manipulate |
| `handle` | (`collection`: [`Collection`](../wiki/@forestadmin.agent.Collection)) => `unknown` | a function that provide a   collection builder on the given collection name |

#### Returns

[`default`](../wiki/@forestadmin.agent.default)

#### Defined in

[packages/agent/src/builder/agent.ts:141](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L141)

___

### start

▸ **start**(): `Promise`<`void`\>

Start the agent.

#### Returns

`Promise`<`void`\>

#### Defined in

[packages/agent/src/builder/agent.ts:152](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L152)

___

### stop

▸ **stop**(): `Promise`<`void`\>

Stop the agent gracefully.

#### Returns

`Promise`<`void`\>

#### Defined in

[packages/agent/src/builder/agent.ts:159](https://github.com/ForestAdmin/agent-nodejs/blob/6c7f5f6/packages/agent/src/builder/agent.ts#L159)
