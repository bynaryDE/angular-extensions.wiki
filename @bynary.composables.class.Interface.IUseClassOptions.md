[@bynary/composables](../wiki/packages) / [@bynary/composables/class](../wiki/@bynary.composables.class) / IUseClassOptions

# Interface: IUseClassOptions

A set of options for [useClass](../wiki/@bynary.composables.class.Function.useClass)

## Properties

### initialValue?

> `optional` **initialValue**: `boolean`

Whether the class should be added initially. Defaults to `true`

#### Example

```ts
const isLoading = useClass('label', { initialValue: false });
```

Will not set the class initially

```html
<my-component class="loading"></my-component>
```

#### Defined in

[class/src/class.composable.ts:21](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/class/src/class.composable.ts#L21)
