# Interface: IBindStorageOptions

[storage/src/public-api](../wiki/storage.src.public-api).IBindStorageOptions

Options for [bindStorage](../wiki/storage.src.public-api#bindstorage).

## Hierarchy

- `IReadFromStorageOptions`

  ↳ **`IBindStorageOptions`**

  ↳↳ [`IUseStorageOptions`](../wiki/storage.src.public-api.IUseStorageOptions)

## Table of contents

### Properties

- [skipInitialRead](../wiki/storage.src.public-api.IBindStorageOptions#skipinitialread)
- [storage](../wiki/storage.src.public-api.IBindStorageOptions#storage)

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

[storage/src/read-from-storage.composable.ts:16](https://github.com/bynaryDE/angular-extensions/blob/cb37eb3/libs/composables/storage/src/read-from-storage.composable.ts#L16)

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

[storage/src/base-storage.ts:12](https://github.com/bynaryDE/angular-extensions/blob/cb37eb3/libs/composables/storage/src/base-storage.ts#L12)
