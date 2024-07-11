[@bynary/composables](../wiki/packages) / [@bynary/composables/storage](../wiki/@bynary.composables.storage) / useStorage

# Function: useStorage()

> **useStorage**\<`T`\>(`key`, `options`?): `WritableSignal`\<`null` \| `T`\>

## Type Parameters

• **T** *extends* `string`

## Parameters

• **key**: `string`

The key to use for the storage

• **options?**: [`IUseStorageOptions`](../wiki/@bynary.composables.storage.Interface.IUseStorageOptions)\<`T`\>

A set of options for the storage

## Returns

`WritableSignal`\<`null` \| `T`\>

A signal that is synced with the given storage

## Defined in

[storage/src/use-storage.composable.ts:53](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/storage/src/use-storage.composable.ts#L53)
