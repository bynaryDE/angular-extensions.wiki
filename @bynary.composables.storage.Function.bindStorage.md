[@bynary/composables](../wiki/packages) / [@bynary/composables/storage](../wiki/@bynary.composables.storage) / bindStorage

# Function: bindStorage()

> **bindStorage**\<`T`\>(`key`, `value`, `options`?): `T`

## Type Parameters

• **T** *extends* `WritableSignal`\<`undefined` \| `null` \| `string`\>

## Parameters

• **key**: `string`

The key to use for the storage

• **value**: `T`

The signal to bind to the storage

• **options?**: [`IBindStorageOptions`](../wiki/@bynary.composables.storage.Interface.IBindStorageOptions)

A set of options for the storage

## Returns

`T`

The passed in signal (`value` parameter)

## Defined in

[storage/src/bind-storage.composable.ts:49](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/storage/src/bind-storage.composable.ts#L49)
