# Interface: IUseModifierOptions

[class/src/public-api](../wiki/class.src.public-api).IUseModifierOptions

A set of options for [useModifier](../wiki/class.src.public-api#usemodifier)

## Hierarchy

- [`IBindModifierOptions`](../wiki/class.src.public-api.IBindModifierOptions)

  ↳ **`IUseModifierOptions`**

## Table of contents

### Properties

- [applyBaseClass](../wiki/class.src.public-api.IUseModifierOptions#applybaseclass)
- [baseClass](../wiki/class.src.public-api.IUseModifierOptions#baseclass)
- [initialValue](../wiki/class.src.public-api.IUseModifierOptions#initialvalue)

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

[IBindModifierOptions](../wiki/class.src.public-api.IBindModifierOptions).[applyBaseClass](../wiki/class.src.public-api.IBindModifierOptions#applybaseclass)

#### Defined in

[class/src/modifier.composable.ts:50](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/class/src/modifier.composable.ts#L50)

___

### baseClass

• `Optional` **baseClass**: `string`

The base class. There is usually one base class per component.

While you're always able to explicitly set a base class vie the options, it's recommended to use the [provideBaseClass](../wiki/class.src.public-api#providebaseclass) function to provide the base class to the component.
Especially, when using [useModifier](../wiki/class.src.public-api#usemodifier)/[bindModifier](../wiki/class.src.public-api#bindmodifier) or [useModifierGroup](../wiki/class.src.public-api#usemodifiergroup)/[bindModifierGroup](../wiki/class.src.public-api#bindmodifiergroup) multiple times in one directive or component.

WARNING: If you don't provide a base class either via `options.baseClass` or via `provideBaseClass`, an error will be thrown!

**`Example`**

```ts
const isLoading = signal(false);

bindModifier('is-loading', isLoading, { baseClass: 'my-button' }); // <my-component class="my-button"></my-component>
```

#### Inherited from

[IBindModifierOptions](../wiki/class.src.public-api.IBindModifierOptions).[baseClass](../wiki/class.src.public-api.IBindModifierOptions#baseclass)

#### Defined in

[class/src/modifier.composable.ts:27](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/class/src/modifier.composable.ts#L27)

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

[class/src/modifier.composable.ts:175](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/class/src/modifier.composable.ts#L175)
