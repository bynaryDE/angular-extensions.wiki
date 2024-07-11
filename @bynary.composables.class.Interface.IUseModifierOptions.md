[@bynary/composables](../wiki/packages) / [@bynary/composables/class](../wiki/@bynary.composables.class) / IUseModifierOptions

# Interface: IUseModifierOptions

A set of options for [useModifier](../wiki/@bynary.composables.class.Function.useModifier)

## Extends

- [`IBindModifierOptions`](../wiki/@bynary.composables.class.Interface.IBindModifierOptions)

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

#### Inherited from

[`IBindModifierOptions`](../wiki/@bynary.composables.class.Interface.IBindModifierOptions).[`baseClass`](../wiki/@bynary.composables.class.Interface.IBindModifierOptions#baseclass)

#### Defined in

[class/src/modifier.composable.ts:26](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/class/src/modifier.composable.ts#L26)

***

### initialValue?

> `optional` **initialValue**: `boolean`

Whether the modifier should be applied initially. Defaults to `true`

#### Examples

When set to `true` or not defined, the modifier will be applied initially:

```ts
// with a base class `my-component`
const isLoading = useModifier('is-loading', { initialValue: true }); // <my-component class="my-component my-component--is-loading"></my-component>
```

When set to `false`, the modifier will not be applied initially:

```ts
// with a base class `my-component`
const isLoading = useModifier('is-loading', { initialValue: false }); // <my-component class="my-component"></my-component>
```

#### Defined in

[class/src/modifier.composable.ts:149](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/class/src/modifier.composable.ts#L149)
