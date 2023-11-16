# Module: storage/src/public-api

## Table of contents

### Interfaces

- [IBindStorageOptions](../wiki/storage.src.public-api.IBindStorageOptions)
- [IReadFromStorageOptions](../wiki/storage.src.public-api.IReadFromStorageOptions)
- [IUseStorageOptions](../wiki/storage.src.public-api.IUseStorageOptions)
- [IWriteToStorageOptions](../wiki/storage.src.public-api.IWriteToStorageOptions)

### Functions

- [bindStorage](../wiki/storage.src.public-api#bindstorage)
- [normalizeBindStorageOptions](../wiki/storage.src.public-api#normalizebindstorageoptions)
- [readFromStorage](../wiki/storage.src.public-api#readfromstorage)
- [useStorageComposable](../wiki/storage.src.public-api#usestoragecomposable)
- [writeToStorage](../wiki/storage.src.public-api#writetostorage)

## Functions

### bindStorage

▸ **bindStorage**\<`T`\>(`key`, `value`, `options?`): `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `WritableSignal`\<`undefined` \| ``null`` \| `string`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `T` |
| `options?` | [`IBindStorageOptions`](../wiki/storage.src.public-api.IBindStorageOptions) |

#### Returns

`T`

#### Defined in

[storage/src/bind-storage.composable.ts:15](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/storage/src/bind-storage.composable.ts#L15)

___

### normalizeBindStorageOptions

▸ **normalizeBindStorageOptions**(`options?`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`IReadFromStorageOptions`](../wiki/storage.src.public-api.IReadFromStorageOptions) |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `skipInitialRead` | `boolean` |
| `storage` | [`Storage`]( https://developer.mozilla.org/en-US/docs/Web/API/Storage ) |

#### Defined in

[storage/src/bind-storage.composable.ts:9](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/storage/src/bind-storage.composable.ts#L9)

___

### readFromStorage

▸ **readFromStorage**\<`T`\>(`key`, `value`, `options?`): `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `WritableSignal`\<`undefined` \| ``null`` \| `string`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `T` |
| `options?` | [`IReadFromStorageOptions`](../wiki/storage.src.public-api.IReadFromStorageOptions) |

#### Returns

`T`

#### Defined in

[storage/src/read-from-storage.composable.ts:10](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/storage/src/read-from-storage.composable.ts#L10)

___

### useStorageComposable

▸ **useStorageComposable**\<`T`\>(`key`, `options?`): `WritableSignal`\<``null`` \| `T`\>

Creates a signal that is synced with the given storage

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The key to use for the storage |
| `options?` | [`IUseStorageOptions`](../wiki/storage.src.public-api.IUseStorageOptions)\<`T`\> | - |

#### Returns

`WritableSignal`\<``null`` \| `T`\>

#### Defined in

[storage/src/use-storage.composable.ts:24](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/storage/src/use-storage.composable.ts#L24)

___

### writeToStorage

▸ **writeToStorage**\<`T`\>(`key`, `value`, `options?`): `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Signal`\<`undefined` \| ``null`` \| `string`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `T` |
| `options?` | [`IWriteToStorageOptions`](../wiki/storage.src.public-api.IWriteToStorageOptions) |

#### Returns

`T`

#### Defined in

[storage/src/write-to-storage.composable.ts:10](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/storage/src/write-to-storage.composable.ts#L10)
