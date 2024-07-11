[@bynary/composables](../wiki/packages) / [@bynary/composables/storage](../wiki/@bynary.composables.storage) / IUseStorageOptions

# Interface: IUseStorageOptions\<T\>

Options for [useStorage](../wiki/@bynary.composables.storage.Function.useStorage)

## Extends

- [`IBindStorageOptions`](../wiki/@bynary.composables.storage.Interface.IBindStorageOptions)

## Type Parameters

• **T** *extends* `string`

## Properties

### initialValue?

> `optional` **initialValue**: `null` \| `T`

The initial value to use for the storage.

#### Default Value

```ts
- The current value from the storage
```

#### Defined in

[storage/src/use-storage.composable.ts:13](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/storage/src/use-storage.composable.ts#L13)

***

### skipInitialRead?

> `optional` **skipInitialRead**: `boolean`

Whether to skip reading the current value from the storage initially.
If set to `true`, the value will be read from the storage only when it changes.

#### Default Value

```ts
false
```

#### Inherited from

[`IBindStorageOptions`](../wiki/@bynary.composables.storage.Interface.IBindStorageOptions).[`skipInitialRead`](../wiki/@bynary.composables.storage.Interface.IBindStorageOptions#skipinitialread)

#### Defined in

[storage/src/read-from-storage.composable.ts:15](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/storage/src/read-from-storage.composable.ts#L15)

***

### storage?

> `optional` **storage**: [`Storage`](https://developer.mozilla.org/docs/Web/API/Storage)

The storage to use.

#### Default Value

```ts
localStorage
```

#### Inherited from

[`IBindStorageOptions`](../wiki/@bynary.composables.storage.Interface.IBindStorageOptions).[`storage`](../wiki/@bynary.composables.storage.Interface.IBindStorageOptions#storage)

#### Defined in

[storage/src/base-storage.ts:11](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/storage/src/base-storage.ts#L11)
