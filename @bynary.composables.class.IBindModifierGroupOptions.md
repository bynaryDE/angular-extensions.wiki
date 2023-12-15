# Interface: IBindModifierGroupOptions

[@bynary/composables/class](../wiki/@bynary.composables.class).IBindModifierGroupOptions

A set of options for [bindModifierGroup](../wiki/@bynary.composables.class#bindmodifiergroup) and [useModifierGroup](../wiki/@bynary.composables.class#usemodifiergroup)

## Table of contents

### Properties

- [baseClass](../wiki/@bynary.composables.class.IBindModifierGroupOptions#baseclass)
- [prefix](../wiki/@bynary.composables.class.IBindModifierGroupOptions#prefix)

## Properties

### baseClass

• `Optional` **baseClass**: `string`

The base CSS class used to create a modifier-class. There is usually one base class per component: `<base-class>--<modifier>`

While you're always able to explicitly set a base class via the options, it's recommended to use the [provideBaseClass](../wiki/@bynary.composables.class#providebaseclass) function to provide the base class to the component.
Especially, when using [useModifier](../wiki/@bynary.composables.class#usemodifier) or [useModifierGroup](../wiki/@bynary.composables.class#usemodifiergroup) multiple times in one directive or component.

WARNING: If you don't provide a base class either via `options.baseClass` or via [provideBaseClass](../wiki/@bynary.composables.class#providebaseclass), an error will be thrown!

**`Example`**

```ts
const color = signal('red');

bindModifierGroup(color, { baseClass: 'my-button' }); // <my-component class="my-button my-button--red"></my-component>
```

#### Defined in

[class/src/modifier-group.composable.ts:26](https://github.com/bynaryDE/angular-extensions/blob/948e83e/libs/composables/class/src/modifier-group.composable.ts#L26)

___

### prefix

• `Optional` **prefix**: `string`

A prefix to prepend to the modifier when creating the modifier class: `<base-class>--<prefix>-<modifier>`

**`Example`**

Without a prefix:

```ts
useModifierGroup('primary', { baseClass: 'button' }); // <my-component class="button button--primary"></my-component>
```

**`Example`**

With a prefix:

```ts
useModifierGroup('primary', { baseClass: 'button', prefix: 'color' }); // <my-component class="button button--color-primary"></my-component>
```

#### Defined in

[class/src/modifier-group.composable.ts:45](https://github.com/bynaryDE/angular-extensions/blob/948e83e/libs/composables/class/src/modifier-group.composable.ts#L45)
