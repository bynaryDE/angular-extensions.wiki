# Interface: IBindModifierOptions

[@bynary/composables/class](../wiki/@bynary.composables.class).IBindModifierOptions

A set of options for [bindModifier](../wiki/@bynary.composables.class#bindmodifier)

## Hierarchy

- **`IBindModifierOptions`**

  ↳ [`IUseModifierOptions`](../wiki/@bynary.composables.class.IUseModifierOptions)

## Table of contents

### Properties

- [applyBaseClass](../wiki/@bynary.composables.class.IBindModifierOptions#applybaseclass)
- [baseClass](../wiki/@bynary.composables.class.IBindModifierOptions#baseclass)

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

[class/src/modifier.composable.ts:50](https://github.com/bynaryDE/angular-extensions/blob/3be7f0a/libs/composables/class/src/modifier.composable.ts#L50)

___

### baseClass

• `Optional` **baseClass**: `string`

The base class. There is usually one base class per component.

While you're always able to explicitly set a base class vie the options, it's recommended to use the [provideBaseClass](../wiki/@bynary.composables.class#providebaseclass) function to provide the base class to the component.
Especially, when using [useModifier](../wiki/@bynary.composables.class#usemodifier)/[bindModifier](../wiki/@bynary.composables.class#bindmodifier) or [useModifierGroup](../wiki/@bynary.composables.class#usemodifiergroup)/[bindModifierGroup](../wiki/@bynary.composables.class#bindmodifiergroup) multiple times in one directive or component.

WARNING: If you don't provide a base class either via `options.baseClass` or via `provideBaseClass`, an error will be thrown!

**`Example`**

```ts
const isLoading = signal(false);

bindModifier('is-loading', isLoading, { baseClass: 'my-button' }); // <my-component class="my-button"></my-component>
```

#### Defined in

[class/src/modifier.composable.ts:27](https://github.com/bynaryDE/angular-extensions/blob/3be7f0a/libs/composables/class/src/modifier.composable.ts#L27)
