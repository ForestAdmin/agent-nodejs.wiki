# Class: Sort

[@forestadmin/datasource-toolkit](../wiki/@forestadmin.datasource-toolkit).Sort

## Hierarchy

- `Array`<{ `ascending`: `boolean` ; `field`: `string`  }\>

  ↳ **`Sort`**

## Table of contents

### Constructors

- [constructor](../wiki/@forestadmin.datasource-toolkit.Sort#constructor-1)

### Properties

- [length](../wiki/@forestadmin.datasource-toolkit.Sort#length-1)
- [[species]](../wiki/@forestadmin.datasource-toolkit.Sort#%5Bspecies%5D-1)

### Accessors

- [projection](../wiki/@forestadmin.datasource-toolkit.Sort#projection-1)

### Methods

- [[iterator]](../wiki/@forestadmin.datasource-toolkit.Sort#%5Biterator%5D-1)
- [[unscopables]](../wiki/@forestadmin.datasource-toolkit.Sort#%5Bunscopables%5D-1)
- [apply](../wiki/@forestadmin.datasource-toolkit.Sort#apply-1)
- [at](../wiki/@forestadmin.datasource-toolkit.Sort#at-1)
- [concat](../wiki/@forestadmin.datasource-toolkit.Sort#concat-1)
- [copyWithin](../wiki/@forestadmin.datasource-toolkit.Sort#copywithin-1)
- [entries](../wiki/@forestadmin.datasource-toolkit.Sort#entries-1)
- [every](../wiki/@forestadmin.datasource-toolkit.Sort#every-1)
- [fill](../wiki/@forestadmin.datasource-toolkit.Sort#fill-1)
- [filter](../wiki/@forestadmin.datasource-toolkit.Sort#filter-1)
- [find](../wiki/@forestadmin.datasource-toolkit.Sort#find-1)
- [findIndex](../wiki/@forestadmin.datasource-toolkit.Sort#findindex-1)
- [flat](../wiki/@forestadmin.datasource-toolkit.Sort#flat-1)
- [flatMap](../wiki/@forestadmin.datasource-toolkit.Sort#flatmap-1)
- [forEach](../wiki/@forestadmin.datasource-toolkit.Sort#foreach-1)
- [includes](../wiki/@forestadmin.datasource-toolkit.Sort#includes-1)
- [indexOf](../wiki/@forestadmin.datasource-toolkit.Sort#indexof-1)
- [inverse](../wiki/@forestadmin.datasource-toolkit.Sort#inverse-1)
- [join](../wiki/@forestadmin.datasource-toolkit.Sort#join-1)
- [keys](../wiki/@forestadmin.datasource-toolkit.Sort#keys-1)
- [lastIndexOf](../wiki/@forestadmin.datasource-toolkit.Sort#lastindexof-1)
- [map](../wiki/@forestadmin.datasource-toolkit.Sort#map-1)
- [nest](../wiki/@forestadmin.datasource-toolkit.Sort#nest-1)
- [pop](../wiki/@forestadmin.datasource-toolkit.Sort#pop-1)
- [push](../wiki/@forestadmin.datasource-toolkit.Sort#push-1)
- [reduce](../wiki/@forestadmin.datasource-toolkit.Sort#reduce-1)
- [reduceRight](../wiki/@forestadmin.datasource-toolkit.Sort#reduceright-1)
- [replaceClauses](../wiki/@forestadmin.datasource-toolkit.Sort#replaceclauses-1)
- [reverse](../wiki/@forestadmin.datasource-toolkit.Sort#reverse-1)
- [shift](../wiki/@forestadmin.datasource-toolkit.Sort#shift-1)
- [slice](../wiki/@forestadmin.datasource-toolkit.Sort#slice-1)
- [some](../wiki/@forestadmin.datasource-toolkit.Sort#some-1)
- [sort](../wiki/@forestadmin.datasource-toolkit.Sort#sort-1)
- [splice](../wiki/@forestadmin.datasource-toolkit.Sort#splice-1)
- [toLocaleString](../wiki/@forestadmin.datasource-toolkit.Sort#tolocalestring-1)
- [toString](../wiki/@forestadmin.datasource-toolkit.Sort#tostring-1)
- [unnest](../wiki/@forestadmin.datasource-toolkit.Sort#unnest-1)
- [unshift](../wiki/@forestadmin.datasource-toolkit.Sort#unshift-1)
- [values](../wiki/@forestadmin.datasource-toolkit.Sort#values-1)
- [from](../wiki/@forestadmin.datasource-toolkit.Sort#from-1)
- [isArray](../wiki/@forestadmin.datasource-toolkit.Sort#isarray-1)
- [of](../wiki/@forestadmin.datasource-toolkit.Sort#of-1)

## Constructors

### constructor

• **new Sort**(`arrayLength`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `arrayLength` | `number` |

#### Inherited from

Array<{ field: string; ascending: boolean }\>.constructor

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1455

• **new Sort**(...`items`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...items` | { `ascending`: `boolean` ; `field`: `string`  }[] |

#### Inherited from

Array<{ field: string; ascending: boolean }\>.constructor

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1456

## Properties

### length

• **length**: `number`

Gets or sets the length of the array. This is a number one higher than the highest index in the array.

#### Inherited from

Array.length

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1273

___

### [species]

▪ `Static` `Readonly` **[species]**: `ArrayConstructor`

#### Inherited from

Array.\_\_@species@65208

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:314

## Accessors

### projection

• `get` **projection**(): [`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Returns

[`Projection`](../wiki/@forestadmin.datasource-toolkit.Projection)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/sort/index.ts:12](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-toolkit/src/interfaces/query/sort/index.ts#L12)

## Methods

### [iterator]

▸ **[iterator]**(): `IterableIterator`<{ `ascending`: `boolean` ; `field`: `string`  }\>

Iterator

#### Returns

`IterableIterator`<{ `ascending`: `boolean` ; `field`: `string`  }\>

#### Inherited from

Array.\_\_@iterator@64697

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:60

___

### [unscopables]

▸ **[unscopables]**(): `Object`

Returns an object whose properties have the value 'true'
when they will be absent when used in a 'with' statement.

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `copyWithin` | `boolean` |
| `entries` | `boolean` |
| `fill` | `boolean` |
| `find` | `boolean` |
| `findIndex` | `boolean` |
| `keys` | `boolean` |
| `values` | `boolean` |

#### Inherited from

Array.\_\_@unscopables@64699

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:99

___

### apply

▸ **apply**(`records`): [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `records` | [`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[] |

#### Returns

[`RecordData`](../wiki/@forestadmin.datasource-toolkit#recorddata-1)[]

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/sort/index.ts:47](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-toolkit/src/interfaces/query/sort/index.ts#L47)

___

### at

▸ **at**(`index`): `Object`

Takes an integer value and returns the item at that index,
allowing for positive and negative integers.
Negative integers count back from the last item in the array.

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `ascending` | `boolean` |
| `field` | `string` |

#### Inherited from

Array.at

#### Defined in

node_modules/@types/node/globals.d.ts:86

___

### concat

▸ **concat**(...`items`): { `ascending`: `boolean` ; `field`: `string`  }[]

Combines two or more arrays.
This method returns a new array without modifying any existing arrays.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...items` | `ConcatArray`<{ `ascending`: `boolean` ; `field`: `string`  }\>[] | Additional arrays and/or items to add to the end of the array. |

#### Returns

{ `ascending`: `boolean` ; `field`: `string`  }[]

#### Inherited from

Array.concat

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1297

▸ **concat**(...`items`): { `ascending`: `boolean` ; `field`: `string`  }[]

Combines two or more arrays.
This method returns a new array without modifying any existing arrays.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...items` | ({ `ascending`: `boolean` ; `field`: `string`  } \| `ConcatArray`<{ `ascending`: `boolean` ; `field`: `string`  }\>)[] | Additional arrays and/or items to add to the end of the array. |

#### Returns

{ `ascending`: `boolean` ; `field`: `string`  }[]

#### Inherited from

Array.concat

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1303

___

### copyWithin

▸ **copyWithin**(`target`, `start`, `end?`): [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

Returns the this object after copying a section of the array identified by start and end
to the same array starting at position target

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `target` | `number` | If target is negative, it is treated as length+target where length is the length of the array. |
| `start` | `number` | If start is negative, it is treated as length+start. If end is negative, it is treated as length+end. |
| `end?` | `number` | If not specified, length of the this object is used as its default value. |

#### Returns

[`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Inherited from

Array.copyWithin

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:64

___

### entries

▸ **entries**(): `IterableIterator`<[`number`, { `ascending`: `boolean` ; `field`: `string`  }]\>

Returns an iterable of key, value pairs for every entry in the array

#### Returns

`IterableIterator`<[`number`, { `ascending`: `boolean` ; `field`: `string`  }]\>

#### Inherited from

Array.entries

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:65

___

### every

▸ **every**<`S`\>(`predicate`, `thisArg?`): this is S[]

Determines whether all the members of an array satisfy the specified test.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `Object` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: { `ascending`: `boolean` ; `field`: `string`  }, `index`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => value is S | A function that accepts up to three arguments. The every method calls the predicate function for each element in the array until the predicate returns a value which is coercible to the Boolean value false, or until the end of the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the predicate function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

this is S[]

#### Inherited from

Array.every

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1380

▸ **every**(`predicate`, `thisArg?`): `boolean`

Determines whether all the members of an array satisfy the specified test.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: { `ascending`: `boolean` ; `field`: `string`  }, `index`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => `unknown` | A function that accepts up to three arguments. The every method calls the predicate function for each element in the array until the predicate returns a value which is coercible to the Boolean value false, or until the end of the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the predicate function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

`boolean`

#### Inherited from

Array.every

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1389

___

### fill

▸ **fill**(`value`, `start?`, `end?`): [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

Changes all array elements from `start` to `end` index to a static `value` and returns the modified array

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `Object` | value to fill array section with |
| `value.ascending` | `boolean` | - |
| `value.field` | `string` | - |
| `start?` | `number` | index to start filling the array at. If start is negative, it is treated as length+start where length is the length of the array. |
| `end?` | `number` | index to stop filling the array at. If end is negative, it is treated as length+end. |

#### Returns

[`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Inherited from

Array.fill

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:53

___

### filter

▸ **filter**<`S`\>(`predicate`, `thisArg?`): `S`[]

Returns the elements of an array that meet the condition specified in a callback function.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `Object` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: { `ascending`: `boolean` ; `field`: `string`  }, `index`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => value is S | A function that accepts up to three arguments. The filter method calls the predicate function one time for each element in the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the predicate function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

`S`[]

#### Inherited from

Array.filter

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1416

▸ **filter**(`predicate`, `thisArg?`): { `ascending`: `boolean` ; `field`: `string`  }[]

Returns the elements of an array that meet the condition specified in a callback function.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: { `ascending`: `boolean` ; `field`: `string`  }, `index`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => `unknown` | A function that accepts up to three arguments. The filter method calls the predicate function one time for each element in the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the predicate function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

{ `ascending`: `boolean` ; `field`: `string`  }[]

#### Inherited from

Array.filter

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1422

___

### find

▸ **find**<`S`\>(`predicate`, `thisArg?`): `S`

Returns the value of the first element in the array where predicate is true, and undefined
otherwise.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `Object` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`this`: `void`, `value`: { `ascending`: `boolean` ; `field`: `string`  }, `index`: `number`, `obj`: { `ascending`: `boolean` ; `field`: `string`  }[]) => value is S | find calls predicate once for each element of the array, in ascending order, until it finds one where predicate returns true. If such an element is found, find immediately returns that element value. Otherwise, find returns undefined. |
| `thisArg?` | `any` | If provided, it will be used as the this value for each invocation of predicate. If it is not provided, undefined is used instead. |

#### Returns

`S`

#### Inherited from

Array.find

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:31

▸ **find**(`predicate`, `thisArg?`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `predicate` | (`value`: { `ascending`: `boolean` ; `field`: `string`  }, `index`: `number`, `obj`: { `ascending`: `boolean` ; `field`: `string`  }[]) => `unknown` |
| `thisArg?` | `any` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `ascending` | `boolean` |
| `field` | `string` |

#### Inherited from

Array.find

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:32

___

### findIndex

▸ **findIndex**(`predicate`, `thisArg?`): `number`

Returns the index of the first element in the array where predicate is true, and -1
otherwise.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: { `ascending`: `boolean` ; `field`: `string`  }, `index`: `number`, `obj`: { `ascending`: `boolean` ; `field`: `string`  }[]) => `unknown` | find calls predicate once for each element of the array, in ascending order, until it finds one where predicate returns true. If such an element is found, findIndex immediately returns that element index. Otherwise, findIndex returns -1. |
| `thisArg?` | `any` | If provided, it will be used as the this value for each invocation of predicate. If it is not provided, undefined is used instead. |

#### Returns

`number`

#### Inherited from

Array.findIndex

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:43

___

### flat

▸ **flat**<`A`, `D`\>(`this`, `depth?`): `FlatArray`<`A`, `D`\>[]

Returns a new array with all sub-array elements concatenated into it recursively up to the
specified depth.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `A` | `A` |
| `D` | extends `number` = ``1`` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `A` | - |
| `depth?` | `D` | The maximum recursion depth |

#### Returns

`FlatArray`<`A`, `D`\>[]

#### Inherited from

Array.flat

#### Defined in

node_modules/typescript/lib/lib.es2019.array.d.ts:81

___

### flatMap

▸ **flatMap**<`U`, `This`\>(`callback`, `thisArg?`): `U`[]

Calls a defined callback function on each element of an array. Then, flattens the result into
a new array.
This is identical to a map followed by flat with depth 1.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | `U` |
| `This` | `undefined` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | (`this`: `This`, `value`: { `ascending`: `boolean` ; `field`: `string`  }, `index`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => `U` \| readonly `U`[] | A function that accepts up to three arguments. The flatMap method calls the callback function one time for each element in the array. |
| `thisArg?` | `This` | An object to which the this keyword can refer in the callback function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

`U`[]

#### Inherited from

Array.flatMap

#### Defined in

node_modules/typescript/lib/lib.es2019.array.d.ts:70

___

### forEach

▸ **forEach**(`callbackfn`, `thisArg?`): `void`

Performs the specified action for each element in an array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`value`: { `ascending`: `boolean` ; `field`: `string`  }, `index`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => `void` | A function that accepts up to three arguments. forEach calls the callbackfn function one time for each element in the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the callbackfn function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

`void`

#### Inherited from

Array.forEach

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1404

___

### includes

▸ **includes**(`searchElement`, `fromIndex?`): `boolean`

Determines whether an array includes a certain element, returning true or false as appropriate.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `searchElement` | `Object` | The element to search for. |
| `searchElement.ascending` | `boolean` | - |
| `searchElement.field` | `string` | - |
| `fromIndex?` | `number` | The position in this array at which to begin searching for searchElement. |

#### Returns

`boolean`

#### Inherited from

Array.includes

#### Defined in

node_modules/typescript/lib/lib.es2016.array.include.d.ts:27

___

### indexOf

▸ **indexOf**(`searchElement`, `fromIndex?`): `number`

Returns the index of the first occurrence of a value in an array, or -1 if it is not present.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `searchElement` | `Object` | The value to locate in the array. |
| `searchElement.ascending` | `boolean` | - |
| `searchElement.field` | `string` | - |
| `fromIndex?` | `number` | The array index at which to begin the search. If fromIndex is omitted, the search starts at index 0. |

#### Returns

`number`

#### Inherited from

Array.indexOf

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1365

___

### inverse

▸ **inverse**(): [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Returns

[`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/sort/index.ts:30](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-toolkit/src/interfaces/query/sort/index.ts#L30)

___

### join

▸ **join**(`separator?`): `string`

Adds all the elements of an array into a string, separated by the specified separator string.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `separator?` | `string` | A string used to separate one element of the array from the next in the resulting string. If omitted, the array elements are separated with a comma. |

#### Returns

`string`

#### Inherited from

Array.join

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1308

___

### keys

▸ **keys**(): `IterableIterator`<`number`\>

Returns an iterable of keys in the array

#### Returns

`IterableIterator`<`number`\>

#### Inherited from

Array.keys

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:70

___

### lastIndexOf

▸ **lastIndexOf**(`searchElement`, `fromIndex?`): `number`

Returns the index of the last occurrence of a specified value in an array, or -1 if it is not present.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `searchElement` | `Object` | The value to locate in the array. |
| `searchElement.ascending` | `boolean` | - |
| `searchElement.field` | `string` | - |
| `fromIndex?` | `number` | The array index at which to begin searching backward. If fromIndex is omitted, the search starts at the last index in the array. |

#### Returns

`number`

#### Inherited from

Array.lastIndexOf

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1371

___

### map

▸ **map**<`U`\>(`callbackfn`, `thisArg?`): `U`[]

Calls a defined callback function on each element of an array, and returns an array that contains the results.

#### Type parameters

| Name |
| :------ |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`value`: { `ascending`: `boolean` ; `field`: `string`  }, `index`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => `U` | A function that accepts up to three arguments. The map method calls the callbackfn function one time for each element in the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the callbackfn function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

`U`[]

#### Inherited from

Array.map

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1410

___

### nest

▸ **nest**(`prefix`): [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Parameters

| Name | Type |
| :------ | :------ |
| `prefix` | `string` |

#### Returns

[`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/sort/index.ts:24](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-toolkit/src/interfaces/query/sort/index.ts#L24)

___

### pop

▸ **pop**(): `Object`

Removes the last element from an array and returns it.
If the array is empty, undefined is returned and the array is not modified.

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `ascending` | `boolean` |
| `field` | `string` |

#### Inherited from

Array.pop

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1286

___

### push

▸ **push**(...`items`): `number`

Appends new elements to the end of an array, and returns the new length of the array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...items` | { `ascending`: `boolean` ; `field`: `string`  }[] | New elements to add to the array. |

#### Returns

`number`

#### Inherited from

Array.push

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1291

___

### reduce

▸ **reduce**(`callbackfn`): `Object`

Calls the specified callback function for all the elements in an array. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`previousValue`: { `ascending`: `boolean` ; `field`: `string`  }, `currentValue`: { `ascending`: `boolean` ; `field`: `string`  }, `currentIndex`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => { `ascending`: `boolean` ; `field`: `string`  } | A function that accepts up to four arguments. The reduce method calls the callbackfn function one time for each element in the array. |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `ascending` | `boolean` |
| `field` | `string` |

#### Inherited from

Array.reduce

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1428

▸ **reduce**(`callbackfn`, `initialValue`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callbackfn` | (`previousValue`: { `ascending`: `boolean` ; `field`: `string`  }, `currentValue`: { `ascending`: `boolean` ; `field`: `string`  }, `currentIndex`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => { `ascending`: `boolean` ; `field`: `string`  } |
| `initialValue` | `Object` |
| `initialValue.ascending` | `boolean` |
| `initialValue.field` | `string` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `ascending` | `boolean` |
| `field` | `string` |

#### Inherited from

Array.reduce

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1429

▸ **reduce**<`U`\>(`callbackfn`, `initialValue`): `U`

Calls the specified callback function for all the elements in an array. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

#### Type parameters

| Name |
| :------ |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`previousValue`: `U`, `currentValue`: { `ascending`: `boolean` ; `field`: `string`  }, `currentIndex`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => `U` | A function that accepts up to four arguments. The reduce method calls the callbackfn function one time for each element in the array. |
| `initialValue` | `U` | If initialValue is specified, it is used as the initial value to start the accumulation. The first call to the callbackfn function provides this value as an argument instead of an array value. |

#### Returns

`U`

#### Inherited from

Array.reduce

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1435

___

### reduceRight

▸ **reduceRight**(`callbackfn`): `Object`

Calls the specified callback function for all the elements in an array, in descending order. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`previousValue`: { `ascending`: `boolean` ; `field`: `string`  }, `currentValue`: { `ascending`: `boolean` ; `field`: `string`  }, `currentIndex`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => { `ascending`: `boolean` ; `field`: `string`  } | A function that accepts up to four arguments. The reduceRight method calls the callbackfn function one time for each element in the array. |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `ascending` | `boolean` |
| `field` | `string` |

#### Inherited from

Array.reduceRight

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1441

▸ **reduceRight**(`callbackfn`, `initialValue`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callbackfn` | (`previousValue`: { `ascending`: `boolean` ; `field`: `string`  }, `currentValue`: { `ascending`: `boolean` ; `field`: `string`  }, `currentIndex`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => { `ascending`: `boolean` ; `field`: `string`  } |
| `initialValue` | `Object` |
| `initialValue.ascending` | `boolean` |
| `initialValue.field` | `string` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `ascending` | `boolean` |
| `field` | `string` |

#### Inherited from

Array.reduceRight

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1442

▸ **reduceRight**<`U`\>(`callbackfn`, `initialValue`): `U`

Calls the specified callback function for all the elements in an array, in descending order. The return value of the callback function is the accumulated result, and is provided as an argument in the next call to the callback function.

#### Type parameters

| Name |
| :------ |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callbackfn` | (`previousValue`: `U`, `currentValue`: { `ascending`: `boolean` ; `field`: `string`  }, `currentIndex`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => `U` | A function that accepts up to four arguments. The reduceRight method calls the callbackfn function one time for each element in the array. |
| `initialValue` | `U` | If initialValue is specified, it is used as the initial value to start the accumulation. The first call to the callbackfn function provides this value as an argument instead of an array value. |

#### Returns

`U`

#### Inherited from

Array.reduceRight

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1448

___

### replaceClauses

▸ **replaceClauses**(`callback`): [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | (`clause`: [`PlainSortClause`](../wiki/@forestadmin.datasource-toolkit#plainsortclause-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>) => [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort) \| [`PlainSortClause`](../wiki/@forestadmin.datasource-toolkit#plainsortclause-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\> \| [`PlainSortClause`](../wiki/@forestadmin.datasource-toolkit#plainsortclause-1)<[`TSchema`](../wiki/@forestadmin.datasource-toolkit#tschema-1), `string`\>[] |

#### Returns

[`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/sort/index.ts:16](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-toolkit/src/interfaces/query/sort/index.ts#L16)

___

### reverse

▸ **reverse**(): { `ascending`: `boolean` ; `field`: `string`  }[]

Reverses the elements in an array in place.
This method mutates the array and returns a reference to the same array.

#### Returns

{ `ascending`: `boolean` ; `field`: `string`  }[]

#### Inherited from

Array.reverse

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1313

___

### shift

▸ **shift**(): `Object`

Removes the first element from an array and returns it.
If the array is empty, undefined is returned and the array is not modified.

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `ascending` | `boolean` |
| `field` | `string` |

#### Inherited from

Array.shift

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1318

___

### slice

▸ **slice**(`start?`, `end?`): { `ascending`: `boolean` ; `field`: `string`  }[]

Returns a copy of a section of an array.
For both start and end, a negative index can be used to indicate an offset from the end of the array.
For example, -2 refers to the second to last element of the array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start?` | `number` | The beginning index of the specified portion of the array. If start is undefined, then the slice begins at index 0. |
| `end?` | `number` | The end index of the specified portion of the array. This is exclusive of the element at the index 'end'. If end is undefined, then the slice extends to the end of the array. |

#### Returns

{ `ascending`: `boolean` ; `field`: `string`  }[]

#### Inherited from

Array.slice

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1328

___

### some

▸ **some**(`predicate`, `thisArg?`): `boolean`

Determines whether the specified callback function returns true for any element of an array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `predicate` | (`value`: { `ascending`: `boolean` ; `field`: `string`  }, `index`: `number`, `array`: { `ascending`: `boolean` ; `field`: `string`  }[]) => `unknown` | A function that accepts up to three arguments. The some method calls the predicate function for each element in the array until the predicate returns a value which is coercible to the Boolean value true, or until the end of the array. |
| `thisArg?` | `any` | An object to which the this keyword can refer in the predicate function. If thisArg is omitted, undefined is used as the this value. |

#### Returns

`boolean`

#### Inherited from

Array.some

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1398

___

### sort

▸ **sort**(`compareFn?`): [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

Sorts an array in place.
This method mutates the array and returns a reference to the same array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `compareFn?` | (`a`: { `ascending`: `boolean` ; `field`: `string`  }, `b`: { `ascending`: `boolean` ; `field`: `string`  }) => `number` | Function used to determine the order of the elements. It is expected to return a negative value if the first argument is less than the second argument, zero if they're equal, and a positive value otherwise. If omitted, the elements are sorted in ascending, ASCII character order. ```ts [11,2,22,1].sort((a, b) => a - b) ``` |

#### Returns

[`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Inherited from

Array.sort

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1339

___

### splice

▸ **splice**(`start`, `deleteCount?`): { `ascending`: `boolean` ; `field`: `string`  }[]

Removes elements from an array and, if necessary, inserts new elements in their place, returning the deleted elements.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start` | `number` | The zero-based location in the array from which to start removing elements. |
| `deleteCount?` | `number` | The number of elements to remove. |

#### Returns

{ `ascending`: `boolean` ; `field`: `string`  }[]

An array containing the elements that were deleted.

#### Inherited from

Array.splice

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1346

▸ **splice**(`start`, `deleteCount`, ...`items`): { `ascending`: `boolean` ; `field`: `string`  }[]

Removes elements from an array and, if necessary, inserts new elements in their place, returning the deleted elements.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start` | `number` | The zero-based location in the array from which to start removing elements. |
| `deleteCount` | `number` | The number of elements to remove. |
| `...items` | { `ascending`: `boolean` ; `field`: `string`  }[] | Elements to insert into the array in place of the deleted elements. |

#### Returns

{ `ascending`: `boolean` ; `field`: `string`  }[]

An array containing the elements that were deleted.

#### Inherited from

Array.splice

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1354

___

### toLocaleString

▸ **toLocaleString**(): `string`

Returns a string representation of an array. The elements are converted to string using their toLocaleString methods.

#### Returns

`string`

#### Inherited from

Array.toLocaleString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1281

___

### toString

▸ **toString**(): `string`

Returns a string representation of an array.

#### Returns

`string`

#### Inherited from

Array.toString

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1277

___

### unnest

▸ **unnest**(): [`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Returns

[`Sort`](../wiki/@forestadmin.datasource-toolkit.Sort)

#### Defined in

[packages/datasource-toolkit/src/interfaces/query/sort/index.ts:34](https://github.com/ForestAdmin/agent-nodejs/blob/ed90aa6/packages/datasource-toolkit/src/interfaces/query/sort/index.ts#L34)

___

### unshift

▸ **unshift**(...`items`): `number`

Inserts new elements at the start of an array, and returns the new length of the array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...items` | { `ascending`: `boolean` ; `field`: `string`  }[] | Elements to insert at the start of the array. |

#### Returns

`number`

#### Inherited from

Array.unshift

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1359

___

### values

▸ **values**(): `IterableIterator`<{ `ascending`: `boolean` ; `field`: `string`  }\>

Returns an iterable of values in the array

#### Returns

`IterableIterator`<{ `ascending`: `boolean` ; `field`: `string`  }\>

#### Inherited from

Array.values

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:75

___

### from

▸ `Static` **from**<`T`\>(`arrayLike`): `T`[]

Creates an array from an array-like object.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `arrayLike` | `ArrayLike`<`T`\> | An array-like object to convert to an array. |

#### Returns

`T`[]

#### Inherited from

Array.from

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:72

▸ `Static` **from**<`T`, `U`\>(`arrayLike`, `mapfn`, `thisArg?`): `U`[]

Creates an array from an iterable object.

#### Type parameters

| Name |
| :------ |
| `T` |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `arrayLike` | `ArrayLike`<`T`\> | An array-like object to convert to an array. |
| `mapfn` | (`v`: `T`, `k`: `number`) => `U` | A mapping function to call on every element of the array. |
| `thisArg?` | `any` | Value of 'this' used to invoke the mapfn. |

#### Returns

`U`[]

#### Inherited from

Array.from

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:80

▸ `Static` **from**<`T`\>(`iterable`): `T`[]

Creates an array from an iterable object.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> \| `ArrayLike`<`T`\> | An iterable object to convert to an array. |

#### Returns

`T`[]

#### Inherited from

Array.from

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:83

▸ `Static` **from**<`T`, `U`\>(`iterable`, `mapfn`, `thisArg?`): `U`[]

Creates an array from an iterable object.

#### Type parameters

| Name |
| :------ |
| `T` |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> \| `ArrayLike`<`T`\> | An iterable object to convert to an array. |
| `mapfn` | (`v`: `T`, `k`: `number`) => `U` | A mapping function to call on every element of the array. |
| `thisArg?` | `any` | Value of 'this' used to invoke the mapfn. |

#### Returns

`U`[]

#### Inherited from

Array.from

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:91

___

### isArray

▸ `Static` **isArray**(`arg`): arg is any[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `arg` | `any` |

#### Returns

arg is any[]

#### Inherited from

Array.isArray

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1460

___

### of

▸ `Static` **of**<`T`\>(...`items`): `T`[]

Returns a new array from a set of elements.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...items` | `T`[] | A set of elements to include in the new array object. |

#### Returns

`T`[]

#### Inherited from

Array.of

#### Defined in

node_modules/typescript/lib/lib.es2015.core.d.ts:86
