# Interface: IBindStorageOptions

[@bynary/composables/storage](../wiki/@bynary.composables.storage).IBindStorageOptions

Options for [bindStorage](../wiki/@bynary.composables.storage#bindstorage).

## Hierarchy

- `IReadFromStorageOptions`

  ↳ **`IBindStorageOptions`**

  ↳↳ [`IUseStorageOptions`](../wiki/@bynary.composables.storage.IUseStorageOptions)

## Table of contents

### Properties

- [skipInitialRead](../wiki/@bynary.composables.storage.IBindStorageOptions#skipinitialread)
- [storage](../wiki/@bynary.composables.storage.IBindStorageOptions#storage)

## Properties

### skipInitialRead

• `Optional` **skipInitialRead**: `boolean`

Whether to skip reading the current value from the storage initially.
If set to `true`, the value will be read from the storage only when it changes.

**`Default Value`**

```ts
false
```

#### Inherited from

IReadFromStorageOptions.skipInitialRead

#### Defined in

[storage/src/read-from-storage.composable.ts:15](https://github.com/bynaryDE/angular-extensions/blob/143c554/libs/composables/storage/src/read-from-storage.composable.ts#L15)

___

### storage

• `Optional` **storage**: [`Storage`]( https://developer.mozilla.org/en-US/docs/Web/API/Storage )

The storage to use.

**`Default Value`**

```ts
localStorage
```

#### Inherited from

IReadFromStorageOptions.storage

#### Defined in

[storage/src/base-storage.ts:11](https://github.com/bynaryDE/angular-extensions/blob/143c554/libs/composables/storage/src/base-storage.ts#L11)
