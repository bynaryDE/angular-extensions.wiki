# Interface: IUseStorageOptions\<T\>

[storage/src/public-api](../wiki/storage.src.public-api).IUseStorageOptions

Options for [useStorage](../wiki/storage.src.public-api#usestorage)

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

## Hierarchy

- [`IBindStorageOptions`](../wiki/storage.src.public-api.IBindStorageOptions)

  ↳ **`IUseStorageOptions`**

## Table of contents

### Properties

- [initialValue](../wiki/storage.src.public-api.IUseStorageOptions#initialvalue)
- [skipInitialRead](../wiki/storage.src.public-api.IUseStorageOptions#skipinitialread)
- [storage](../wiki/storage.src.public-api.IUseStorageOptions#storage)

## Properties

### initialValue

• `Optional` **initialValue**: ``null`` \| `T`

The initial value to use for the storage.

**`Default Value`**

```ts
- The current value from the storage
```

#### Defined in

[storage/src/use-storage.composable.ts:14](https://github.com/bynaryDE/angular-extensions/blob/6eaf757/libs/composables/storage/src/use-storage.composable.ts#L14)

___

### skipInitialRead

• `Optional` **skipInitialRead**: `boolean`

Whether to skip reading the current value from the storage initially.
If set to `true`, the value will be read from the storage only when it changes.

**`Default Value`**

```ts
false
```

#### Inherited from

[IBindStorageOptions](../wiki/storage.src.public-api.IBindStorageOptions).[skipInitialRead](../wiki/storage.src.public-api.IBindStorageOptions#skipinitialread)

#### Defined in

[storage/src/read-from-storage.composable.ts:16](https://github.com/bynaryDE/angular-extensions/blob/6eaf757/libs/composables/storage/src/read-from-storage.composable.ts#L16)

___

### storage

• `Optional` **storage**: [`Storage`]( https://developer.mozilla.org/en-US/docs/Web/API/Storage )

The storage to use.

**`Default Value`**

```ts
localStorage
```

#### Inherited from

[IBindStorageOptions](../wiki/storage.src.public-api.IBindStorageOptions).[storage](../wiki/storage.src.public-api.IBindStorageOptions#storage)

#### Defined in

[storage/src/base-storage.ts:12](https://github.com/bynaryDE/angular-extensions/blob/6eaf757/libs/composables/storage/src/base-storage.ts#L12)
