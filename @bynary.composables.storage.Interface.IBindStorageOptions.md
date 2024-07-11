[@bynary/composables](../wiki/packages) / [@bynary/composables/storage](../wiki/@bynary.composables.storage) / IBindStorageOptions

# Interface: IBindStorageOptions

Options for [bindStorage](../wiki/@bynary.composables.storage.Function.bindStorage).

## Extends

- `IReadFromStorageOptions`

## Extended by

- [`IUseStorageOptions`](../wiki/@bynary.composables.storage.Interface.IUseStorageOptions)

## Properties

### skipInitialRead?

> `optional` **skipInitialRead**: `boolean`

Whether to skip reading the current value from the storage initially.
If set to `true`, the value will be read from the storage only when it changes.

#### Default Value

```ts
false
```

#### Inherited from

`IReadFromStorageOptions.skipInitialRead`

#### Defined in

[storage/src/read-from-storage.composable.ts:15](https://github.com/bynaryDE/angular-extensions/blob/300e7e2a61055b2a862201157b9851536d259f80/libs/composables/storage/src/read-from-storage.composable.ts#L15)

***

### storage?

> `optional` **storage**: [`Storage`](https://developer.mozilla.org/docs/Web/API/Storage)

The storage to use.

#### Default Value

```ts
localStorage
```

#### Inherited from

`IReadFromStorageOptions.storage`

#### Defined in

[storage/src/base-storage.ts:11](https://github.com/bynaryDE/angular-extensions/blob/300e7e2a61055b2a862201157b9851536d259f80/libs/composables/storage/src/base-storage.ts#L11)
