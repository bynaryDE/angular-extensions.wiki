[@bynary/composables](../README.md) / [Exports](../modules.md) / [@bynary/composables/class](../modules/bynary_composables_class.md) / IBindModifierGroupOptions

# Interface: IBindModifierGroupOptions

[@bynary/composables/class](../modules/bynary_composables_class.md).IBindModifierGroupOptions

A set of options for [bindModifierGroup](../modules/bynary_composables_class.md#bindmodifiergroup) and [useModifierGroup](../modules/bynary_composables_class.md#usemodifiergroup)

## Table of contents

### Properties

- [applyBaseClass](bynary_composables_class.IBindModifierGroupOptions.md#applybaseclass)
- [baseClass](bynary_composables_class.IBindModifierGroupOptions.md#baseclass)
- [prefix](bynary_composables_class.IBindModifierGroupOptions.md#prefix)

## Properties

### applyBaseClass

• `Optional` **applyBaseClass**: `boolean`

Whether to apply the base class to the host element. Defaults to `true`

**`Example`**

If `true` or not defined, the base class will be applied to the host element, no matter the signal's value:

```ts
const color = signal('red');

bindModifierGroup(color, { baseClass: 'my-button' }); // <my-component class="my-button my-button--red"></my-component>
```

**`Example`**

If `false`, the base class will not be applied to the host element, no matter the signal's value:

```ts
const color = signal('red');

bindModifierGroup(color, { baseClass: 'my-button', applyBaseClass: false }); // <my-component class="my-button--red"></my-component>
```

#### Defined in

[class/src/modifier-group.composable.ts:50](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/class/src/modifier-group.composable.ts#L50)

___

### baseClass

• `Optional` **baseClass**: `string`

The base class. There is usually one base class per component.

While you're always able to explicitly set a base class vie the options, it's recommended to use the [provideBaseClass](../modules/bynary_composables_class.md#providebaseclass) function to provide the base class to the component.
Especially, when using [useModifier](../modules/bynary_composables_class.md#usemodifier) or [useModifierGroup](../modules/bynary_composables_class.md#usemodifiergroup) multiple times in one directive or component.

WARNING: If you don't provide a base class either via `options.baseClass` or via `provideBaseClass`, an error will be thrown!

**`Example`**

```ts
const color = signal('red');

bindModifierGroup(color, { baseClass: 'my-button' }); // <my-component class="my-button my-button--red"></my-component>
```

#### Defined in

[class/src/modifier-group.composable.ts:27](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/class/src/modifier-group.composable.ts#L27)

___

### prefix

• `Optional` **prefix**: `string`

A prefix to prepend to the modifier class.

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

[class/src/modifier-group.composable.ts:69](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/class/src/modifier-group.composable.ts#L69)
