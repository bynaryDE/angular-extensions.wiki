# Interface: IUseClassOptions

[@bynary/composables/class](../wiki/@bynary.composables.class).IUseClassOptions

A set of options for [useClass](../wiki/@bynary.composables.class#useclass)

## Table of contents

### Properties

- [initialValue](../wiki/@bynary.composables.class.IUseClassOptions#initialvalue)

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

[class/src/class.composable.ts:22](https://github.com/bynaryDE/angular-extensions/blob/695591e/libs/composables/class/src/class.composable.ts#L22)
