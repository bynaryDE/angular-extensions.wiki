[@bynary/composables](../wiki/packages) / [@bynary/composables/class](../wiki/@bynary.composables.class) / IBindModifierGroupOptions

# Interface: IBindModifierGroupOptions

A set of options for [bindModifierGroup](../wiki/@bynary.composables.class.Function.bindModifierGroup) and [useModifierGroup](../wiki/@bynary.composables.class.Function.useModifierGroup)

## Properties

### baseClass?

> `optional` **baseClass**: `string`

The base CSS class used to create a modifier-class. There is usually one base class per component: `<base-class>--<modifier>`

While you're always able to explicitly set a base class via the options, it's recommended to use the [provideBaseClass](../wiki/@bynary.composables.class.Function.provideBaseClass) function to provide the base class to the component.
Especially, when using [useModifier](../wiki/@bynary.composables.class.Function.useModifier) or [useModifierGroup](../wiki/@bynary.composables.class.Function.useModifierGroup) multiple times in one directive or component.

WARNING: If you don't provide a base class either via `options.baseClass` or via [provideBaseClass](../wiki/@bynary.composables.class.Function.provideBaseClass), an error will be thrown!

#### Example

```ts
const color = signal('red');

bindModifierGroup(color, { baseClass: 'my-button' }); // <my-component class="my-button my-button--red"></my-component>
```

#### Defined in

[class/src/modifier-group.composable.ts:26](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/class/src/modifier-group.composable.ts#L26)

***

### prefix?

> `optional` **prefix**: `string`

A prefix to prepend to the modifier when creating the modifier class: `<base-class>--<prefix>-<modifier>`

#### Examples

Without a prefix:

```ts
useModifierGroup('primary', { baseClass: 'button' }); // <my-component class="button button--primary"></my-component>
```

With a prefix:

```ts
useModifierGroup('primary', { baseClass: 'button', prefix: 'color' }); // <my-component class="button button--color-primary"></my-component>
```

#### Defined in

[class/src/modifier-group.composable.ts:45](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/class/src/modifier-group.composable.ts#L45)
