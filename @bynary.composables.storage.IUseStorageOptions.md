# Interface: IUseStorageOptions\<T\>

[@bynary/composables/storage](../wiki/@bynary.composables.storage).IUseStorageOptions

Options for [useStorage](../wiki/@bynary.composables.storage#usestorage)

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

## Hierarchy

- [`IBindStorageOptions`](../wiki/@bynary.composables.storage.IBindStorageOptions)

  ↳ **`IUseStorageOptions`**

## Table of contents

### Properties

- [initialValue](../wiki/@bynary.composables.storage.IUseStorageOptions#initialvalue)
- [skipInitialRead](../wiki/@bynary.composables.storage.IUseStorageOptions#skipinitialread)
- [storage](../wiki/@bynary.composables.storage.IUseStorageOptions#storage)

## Properties

### initialValue

• `Optional` **initialValue**: ``null`` \| `T`

The initial value to use for the storage.

**`Default Value`**

```ts
- The current value from the storage
```

#### Defined in

[storage/src/use-storage.composable.ts:13](https://github.com/bynaryDE/angular-extensions/blob/993ef83/libs/composables/storage/src/use-storage.composable.ts#L13)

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

[IBindStorageOptions](../wiki/@bynary.composables.storage.IBindStorageOptions).[skipInitialRead](../wiki/@bynary.composables.storage.IBindStorageOptions#skipinitialread)

#### Defined in

[storage/src/read-from-storage.composable.ts:15](https://github.com/bynaryDE/angular-extensions/blob/993ef83/libs/composables/storage/src/read-from-storage.composable.ts#L15)

___

### storage

• `Optional` **storage**: [`Storage`]( https://developer.mozilla.org/en-US/docs/Web/API/Storage )

The storage to use.

**`Default Value`**

```ts
localStorage
```

#### Inherited from

[IBindStorageOptions](../wiki/@bynary.composables.storage.IBindStorageOptions).[storage](../wiki/@bynary.composables.storage.IBindStorageOptions#storage)

#### Defined in

[storage/src/base-storage.ts:11](https://github.com/bynaryDE/angular-extensions/blob/993ef83/libs/composables/storage/src/base-storage.ts#L11)
