# Module: @bynary/composables/storage

Composables for reading and writing data to the storage of the browser.

## Table of contents

### Interfaces

- [IBindStorageOptions](../wiki/@bynary.composables.storage.IBindStorageOptions)
- [IUseStorageOptions](../wiki/@bynary.composables.storage.IUseStorageOptions)

### Functions

- [bindStorage](../wiki/@bynary.composables.storage#bindstorage)
- [useStorage](../wiki/@bynary.composables.storage#usestorage)

## Functions

### bindStorage

▸ **bindStorage**\<`T`\>(`key`, `value`, `options?`): `T`

Binds the given signal to the storage.
When the value of the signal changes, it will be written to the storage.
When the value in the storage changes, the signal will be updated.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `WritableSignal`\<`undefined` \| ``null`` \| `string`\> |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The key to use for the storage |
| `value` | `T` | The signal to bind to the storage |
| `options?` | [`IBindStorageOptions`](../wiki/@bynary.composables.storage.IBindStorageOptions) | A set of options for the storage |

#### Returns

`T`

The passed in signal (`value` parameter)

**`Example`**

```ts
const name = signal('Jane');

// will set the value in the storage to 'Jane', even if it was previously set to something else
bindStorage('name', name); // localStorage.getItem('name') === 'Jane';

// changing the signal directly will update the storage
name.set('Alice'); // localStorage.getItem('name') === 'Alice';

// changing the value in the storage will update the signal
localStorage.setItem('name', 'Mary'); // name() === 'Mary';
```

#### Defined in

[storage/src/bind-storage.composable.ts:49](https://github.com/bynaryDE/angular-extensions/blob/0c101dd/libs/composables/storage/src/bind-storage.composable.ts#L49)

___

### useStorage

▸ **useStorage**\<`T`\>(`key`, `options?`): `WritableSignal`\<``null`` \| `T`\>

Creates a signal that is synced with the given storage.
When the value of the signal changes, it will be written to the storage.
When the value in the storage changes, the signal will be updated.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The key to use for the storage |
| `options?` | [`IUseStorageOptions`](../wiki/@bynary.composables.storage.IUseStorageOptions)\<`T`\> | A set of options for the storage |

#### Returns

`WritableSignal`\<``null`` \| `T`\>

A signal that is synced with the given storage

**`Example`**

```ts
// will set the value in the storage to 'Jane', even if it was previously set to something else
const name = useStorage('name', { initialValue: 'Jane' }); // localStorage.getItem('name') === 'Jane';

// changing the signal directly will update the storage
name.set('Alice'); // localStorage.getItem('name') === 'Alice';

// changing the value in the storage will update the signal
localStorage.setItem('name', 'Mary'); // name() === 'Mary';
```

#### Defined in

[storage/src/use-storage.composable.ts:53](https://github.com/bynaryDE/angular-extensions/blob/0c101dd/libs/composables/storage/src/use-storage.composable.ts#L53)
