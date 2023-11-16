[@bynary/composables](../README.md) / [Exports](../modules.md) / [@bynary/composables/class](../modules/bynary_composables_class.md) / IBindModifierOptions

# Interface: IBindModifierOptions

[@bynary/composables/class](../modules/bynary_composables_class.md).IBindModifierOptions

A set of options for [bindModifier](../modules/bynary_composables_class.md#bindmodifier)

## Hierarchy

- **`IBindModifierOptions`**

  ↳ [`IUseModifierOptions`](bynary_composables_class.IUseModifierOptions.md)

## Table of contents

### Properties

- [applyBaseClass](bynary_composables_class.IBindModifierOptions.md#applybaseclass)
- [baseClass](bynary_composables_class.IBindModifierOptions.md#baseclass)

## Properties

### applyBaseClass

• `Optional` **applyBaseClass**: `boolean`

Whether to apply the base class to the host element. Defaults to `true`

**`Example`**

If `true` or not defined, the base class will be applied to the host element, no matter the signal's value:

```ts
const isLoading = signal(true);

bindModifier('is-loading', isLoading, { baseClass: 'my-component' }); // <my-component class="my-component my-component--is-loading"></my-component>
```

**`Example`**

If `false`, the base class will not be applied to the host element, no matter the signal's value:

```ts
const isLoading = signal(true);

bindModifier('is-loading', isLoading, { baseClass: 'my-component', applyBaseClass: false }); // <my-component class="my-component--is-loading"></my-component>
```

#### Defined in

[class/src/modifier.composable.ts:50](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/class/src/modifier.composable.ts#L50)

___

### baseClass

• `Optional` **baseClass**: `string`

The base class. There is usually one base class per component.

While you're always able to explicitly set a base class vie the options, it's recommended to use the [provideBaseClass](../modules/bynary_composables_class.md#providebaseclass) function to provide the base class to the component.
Especially, when using [useModifier](../modules/bynary_composables_class.md#usemodifier)/[bindModifier](../modules/bynary_composables_class.md#bindmodifier) or [useModifierGroup](../modules/bynary_composables_class.md#usemodifiergroup)/[bindModifierGroup](../modules/bynary_composables_class.md#bindmodifiergroup) multiple times in one directive or component.

WARNING: If you don't provide a base class either via `options.baseClass` or via `provideBaseClass`, an error will be thrown!

**`Example`**

```ts
const isLoading = signal(false);

bindModifier('is-loading', isLoading, { baseClass: 'my-button' }); // <my-component class="my-button"></my-component>
```

#### Defined in

[class/src/modifier.composable.ts:27](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/class/src/modifier.composable.ts#L27)
