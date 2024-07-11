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

[class/src/class.composable.ts:21](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/class/src/class.composable.ts#L21)
