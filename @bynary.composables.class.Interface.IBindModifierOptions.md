[@bynary/composables](../wiki/packages) / [@bynary/composables/class](../wiki/@bynary.composables.class) / IBindModifierOptions

# Interface: IBindModifierOptions

A set of options for [bindModifier](../wiki/@bynary.composables.class.Function.bindModifier)

## Extended by

- [`IUseModifierOptions`](../wiki/@bynary.composables.class.Interface.IUseModifierOptions)

## Properties

### baseClass?

> `optional` **baseClass**: `string`

The base class. There is usually one base class per component.

While you're always able to explicitly set a base class via the options, it's recommended to use the [provideBaseClass](../wiki/@bynary.composables.class.Function.provideBaseClass) function to provide the base class to the component.
Especially, when using [useModifier](../wiki/@bynary.composables.class.Function.useModifier)/[bindModifier](../wiki/@bynary.composables.class.Function.bindModifier) or [useModifierGroup](../wiki/@bynary.composables.class.Function.useModifierGroup)/[bindModifierGroup](../wiki/@bynary.composables.class.Function.bindModifierGroup) multiple times in one directive or component.

WARNING: If you don't provide a base class either via `options.baseClass` or via `provideBaseClass`, an error will be thrown!

#### Example

```ts
const isLoading = signal(false);

bindModifier('is-loading', isLoading, { baseClass: 'my-button' }); // <my-component class="my-button"></my-component>
```

#### Defined in

[class/src/modifier.composable.ts:26](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/class/src/modifier.composable.ts#L26)
