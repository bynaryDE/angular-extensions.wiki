[@bynary/composables](../README.md) / [Exports](../modules.md) / @bynary/composables/storage

# Module: @bynary/composables/storage

## Table of contents

### Interfaces

- [IBindStorageOptions](../interfaces/bynary_composables_storage.IBindStorageOptions.md)
- [IReadFromStorageOptions](../interfaces/bynary_composables_storage.IReadFromStorageOptions.md)
- [IUseStorageOptions](../interfaces/bynary_composables_storage.IUseStorageOptions.md)
- [IWriteToStorageOptions](../interfaces/bynary_composables_storage.IWriteToStorageOptions.md)

### Functions

- [bindStorage](bynary_composables_storage.md#bindstorage)
- [normalizeBindStorageOptions](bynary_composables_storage.md#normalizebindstorageoptions)
- [readFromStorage](bynary_composables_storage.md#readfromstorage)
- [useStorageComposable](bynary_composables_storage.md#usestoragecomposable)
- [writeToStorage](bynary_composables_storage.md#writetostorage)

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
| `options?` | [`IBindStorageOptions`](../interfaces/bynary_composables_storage.IBindStorageOptions.md) |

#### Returns

`T`

#### Defined in

[storage/src/bind-storage.composable.ts:15](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/storage/src/bind-storage.composable.ts#L15)

___

### normalizeBindStorageOptions

▸ **normalizeBindStorageOptions**(`options?`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`IReadFromStorageOptions`](../interfaces/bynary_composables_storage.IReadFromStorageOptions.md) |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `skipInitialRead` | `boolean` |
| `storage` | [`Storage`]( https://developer.mozilla.org/en-US/docs/Web/API/Storage ) |

#### Defined in

[storage/src/bind-storage.composable.ts:9](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/storage/src/bind-storage.composable.ts#L9)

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
| `options?` | [`IReadFromStorageOptions`](../interfaces/bynary_composables_storage.IReadFromStorageOptions.md) |

#### Returns

`T`

#### Defined in

[storage/src/read-from-storage.composable.ts:10](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/storage/src/read-from-storage.composable.ts#L10)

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
| `options?` | [`IUseStorageOptions`](../interfaces/bynary_composables_storage.IUseStorageOptions.md)\<`T`\> | - |

#### Returns

`WritableSignal`\<``null`` \| `T`\>

#### Defined in

[storage/src/use-storage.composable.ts:24](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/storage/src/use-storage.composable.ts#L24)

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
| `options?` | [`IWriteToStorageOptions`](../interfaces/bynary_composables_storage.IWriteToStorageOptions.md) |

#### Returns

`T`

#### Defined in

[storage/src/write-to-storage.composable.ts:10](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/storage/src/write-to-storage.composable.ts#L10)
