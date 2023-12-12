# Interface: IBindModifierOptions

[@bynary/composables/class](../wiki/@bynary.composables.class).IBindModifierOptions

A set of options for [bindModifier](../wiki/@bynary.composables.class#bindmodifier)

## Hierarchy

- **`IBindModifierOptions`**

  ↳ [`IUseModifierOptions`](../wiki/@bynary.composables.class.IUseModifierOptions)

## Table of contents

### Properties

- [baseClass](../wiki/@bynary.composables.class.IBindModifierOptions#baseclass)

## Properties

### baseClass

• `Optional` **baseClass**: `string`

The base class. There is usually one base class per component.

While you're always able to explicitly set a base class via the options, it's recommended to use the [provideBaseClass](../wiki/@bynary.composables.class#providebaseclass) function to provide the base class to the component.
Especially, when using [useModifier](../wiki/@bynary.composables.class#usemodifier)/[bindModifier](../wiki/@bynary.composables.class#bindmodifier) or [useModifierGroup](../wiki/@bynary.composables.class#usemodifiergroup)/[bindModifierGroup](../wiki/@bynary.composables.class#bindmodifiergroup) multiple times in one directive or component.

WARNING: If you don't provide a base class either via `options.baseClass` or via `provideBaseClass`, an error will be thrown!

**`Example`**

```ts
const isLoading = signal(false);

bindModifier('is-loading', isLoading, { baseClass: 'my-button' }); // <my-component class="my-button"></my-component>
```

#### Defined in

[class/src/modifier.composable.ts:26](https://github.com/bynaryDE/angular-extensions/blob/916a037/libs/composables/class/src/modifier.composable.ts#L26)
