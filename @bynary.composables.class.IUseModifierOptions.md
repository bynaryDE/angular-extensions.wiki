# Interface: IUseModifierOptions

[@bynary/composables/class](../wiki/@bynary.composables.class).IUseModifierOptions

A set of options for [useModifier](../wiki/@bynary.composables.class#usemodifier)

## Hierarchy

- [`IBindModifierOptions`](../wiki/@bynary.composables.class.IBindModifierOptions)

  ↳ **`IUseModifierOptions`**

## Table of contents

### Properties

- [applyBaseClass](../wiki/@bynary.composables.class.IUseModifierOptions#applybaseclass)
- [baseClass](../wiki/@bynary.composables.class.IUseModifierOptions#baseclass)
- [initialValue](../wiki/@bynary.composables.class.IUseModifierOptions#initialvalue)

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

#### Inherited from

[IBindModifierOptions](../wiki/@bynary.composables.class.IBindModifierOptions).[applyBaseClass](../wiki/@bynary.composables.class.IBindModifierOptions#applybaseclass)

#### Defined in

[class/src/modifier.composable.ts:50](https://github.com/bynaryDE/angular-extensions/blob/59a6400/libs/composables/class/src/modifier.composable.ts#L50)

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

#### Inherited from

[IBindModifierOptions](../wiki/@bynary.composables.class.IBindModifierOptions).[baseClass](../wiki/@bynary.composables.class.IBindModifierOptions#baseclass)

#### Defined in

[class/src/modifier.composable.ts:27](https://github.com/bynaryDE/angular-extensions/blob/59a6400/libs/composables/class/src/modifier.composable.ts#L27)

___

### initialValue

• `Optional` **initialValue**: `boolean`

Whether the modifier should be applied initially. Defaults to `true`

**`Example`**

When set to `true` or not defined, the modifier will be applied initially:

```ts
// with a base class `my-component`
const isLoading = useModifier('is-loading', { initialValue: true }); // <my-component class="my-component my-component--is-loading"></my-component>
```

**`Example`**

When set to `false`, the modifier will not be applied initially:

```ts
// with a base class `my-component`
const isLoading = useModifier('is-loading', { initialValue: false }); // <my-component class="my-component"></my-component>
```

#### Defined in

[class/src/modifier.composable.ts:175](https://github.com/bynaryDE/angular-extensions/blob/59a6400/libs/composables/class/src/modifier.composable.ts#L175)
