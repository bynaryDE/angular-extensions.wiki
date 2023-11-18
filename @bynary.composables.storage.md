# Module: @bynary/composables/storage

## Table of contents

### Interfaces

- [IBindStorageOptions](../wiki/@bynary.composables.storage.IBindStorageOptions)
- [IReadFromStorageOptions](../wiki/@bynary.composables.storage.IReadFromStorageOptions)
- [IUseStorageOptions](../wiki/@bynary.composables.storage.IUseStorageOptions)
- [IWriteToStorageOptions](../wiki/@bynary.composables.storage.IWriteToStorageOptions)

### Functions

- [bindStorage](../wiki/@bynary.composables.storage#bindstorage)
- [normalizeBindStorageOptions](../wiki/@bynary.composables.storage#normalizebindstorageoptions)
- [readFromStorage](../wiki/@bynary.composables.storage#readfromstorage)
- [useStorageComposable](../wiki/@bynary.composables.storage#usestoragecomposable)
- [writeToStorage](../wiki/@bynary.composables.storage#writetostorage)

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
| `options?` | [`IBindStorageOptions`](../wiki/@bynary.composables.storage.IBindStorageOptions) |

#### Returns

`T`

#### Defined in

[storage/src/bind-storage.composable.ts:15](https://github.com/bynaryDE/angular-extensions/blob/4820f96/libs/composables/storage/src/bind-storage.composable.ts#L15)

___

### normalizeBindStorageOptions

▸ **normalizeBindStorageOptions**(`options?`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`IReadFromStorageOptions`](../wiki/@bynary.composables.storage.IReadFromStorageOptions) |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `skipInitialRead` | `boolean` |
| `storage` | [`Storage`]( https://developer.mozilla.org/en-US/docs/Web/API/Storage ) |

#### Defined in

[storage/src/bind-storage.composable.ts:9](https://github.com/bynaryDE/angular-extensions/blob/4820f96/libs/composables/storage/src/bind-storage.composable.ts#L9)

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
| `options?` | [`IReadFromStorageOptions`](../wiki/@bynary.composables.storage.IReadFromStorageOptions) |

#### Returns

`T`

#### Defined in

[storage/src/read-from-storage.composable.ts:10](https://github.com/bynaryDE/angular-extensions/blob/4820f96/libs/composables/storage/src/read-from-storage.composable.ts#L10)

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
| `options?` | [`IUseStorageOptions`](../wiki/@bynary.composables.storage.IUseStorageOptions)\<`T`\> | - |

#### Returns

`WritableSignal`\<``null`` \| `T`\>

#### Defined in

[storage/src/use-storage.composable.ts:24](https://github.com/bynaryDE/angular-extensions/blob/4820f96/libs/composables/storage/src/use-storage.composable.ts#L24)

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
| `options?` | [`IWriteToStorageOptions`](../wiki/@bynary.composables.storage.IWriteToStorageOptions) |

#### Returns

`T`

#### Defined in

[storage/src/write-to-storage.composable.ts:10](https://github.com/bynaryDE/angular-extensions/blob/4820f96/libs/composables/storage/src/write-to-storage.composable.ts#L10)
