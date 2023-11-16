# Interface: IUseClassOptions

[class/src/public-api](../wiki/class.src.public-api).IUseClassOptions

A set of options for [useClass](../wiki/class.src.public-api#useclass)

## Table of contents

### Properties

- [initialValue](../wiki/class.src.public-api.IUseClassOptions#initialvalue)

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

[class/src/class.composable.ts:22](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/class/src/class.composable.ts#L22)
