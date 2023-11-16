[@bynary/composables](../README.md) / [Exports](../modules.md) / [@bynary/composables/class](../modules/bynary_composables_class.md) / IUseClassOptions

# Interface: IUseClassOptions

[@bynary/composables/class](../modules/bynary_composables_class.md).IUseClassOptions

A set of options for [useClass](../modules/bynary_composables_class.md#useclass)

## Table of contents

### Properties

- [initialValue](bynary_composables_class.IUseClassOptions.md#initialvalue)

## Properties

### initialValue

• `Optional` **initialValue**: `boolean`

Whether the class should be added initially. Defaults to `true`

**`Example`**

```ts
const isLoading = useClass('label', { initialValue: false });
```

Will not set the class initially

```html
<my-component class="loading"></my-component>
```

#### Defined in

[class/src/class.composable.ts:22](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/class/src/class.composable.ts#L22)
