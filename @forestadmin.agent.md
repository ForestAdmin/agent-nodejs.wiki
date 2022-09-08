# Module: @forestadmin/agent

## Table of contents

### Classes

- [Agent](../wiki/@forestadmin.agent.Agent)
- [Collection](../wiki/@forestadmin.agent.Collection)

### Type aliases

- [AgentOptions](../wiki/@forestadmin.agent#agentoptions-1)

### Functions

- [createAgent](../wiki/@forestadmin.agent#createagent-1)

## Type aliases

### AgentOptions

Ƭ **AgentOptions**: `Object`

Options to configure behavior of an agent's forestadmin driver

#### Type declaration

| Name | Type |
| :------ | :------ |
| `agentUrl` | `string` |
| `authSecret` | `string` |
| `clientId?` | `string` \| ``null`` |
| `customizeErrorMessage?` | (`error`: `Error`) => `string` \| ``null`` \| ``null`` |
| `envSecret` | `string` |
| `forestServerUrl?` | `string` |
| `isProduction` | `boolean` |
| `logger?` | `Logger` |
| `loggerLevel?` | `LoggerLevel` |
| `permissionsCacheDurationInSeconds?` | `number` |
| `prefix?` | `string` |
| `schemaPath?` | `string` |
| `typingsMaxDepth?` | `number` |
| `typingsPath?` | `string` \| ``null`` |

#### Defined in

[packages/agent/src/types.ts:4](https://github.com/ForestAdmin/agent-nodejs/blob/1c00029/packages/agent/src/types.ts#L4)

## Functions

### createAgent

▸ **createAgent**<`S`\>(`options`): [`Agent`](../wiki/@forestadmin.agent.Agent)<`S`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `TSchema` = `TSchema` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`AgentOptions`](../wiki/@forestadmin.agent#agentoptions-1) |

#### Returns

[`Agent`](../wiki/@forestadmin.agent.Agent)<`S`\>

#### Defined in

[packages/agent/src/index.ts:10](https://github.com/ForestAdmin/agent-nodejs/blob/1c00029/packages/agent/src/index.ts#L10)
