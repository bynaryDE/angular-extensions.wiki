[@bynary/composables](../wiki/packages) / [@bynary/composables/attribute](../wiki/@bynary.composables.attribute) / useAttribute

# Function: useAttribute()

> **useAttribute**(`attributeName`, `options`?): `WritableSignal`\<`string` \| `null` \| `undefined`\>

Creates a signal that binds its value as an attribute on the host element or a different target element.

## Parameters

• **attributeName**: `string`

The name of the attribute

• **options?**: [`IUseAttributeOptions`](../wiki/@bynary.composables.attribute.Interface.IUseAttributeOptions)

A set of [options](../wiki/@bynary.composables.attribute.Interface.IUseAttributeOptions)

## Returns

`WritableSignal`\<`string` \| `null` \| `undefined`\>

A signal holding the value of the attribute

## Examples

By default, this composable will read the value of the attribute from the usage in the template

```ts
import { useAttribute } from '@bynary/composables/attribute';

@Component({
    selector: 'my-component'
})
class MyComponent {

    label = useAttribute('label');
}
```
```html
<my-component #myComponent label="foo"></my-component>
```

This will output:

```html
<my-component label="foo"></my-component>
```

You can also change the value of the attribute programmatically by using the returned signal:

```ts
import { useAttribute } from '@bynary/composables/attribute';

@Component({
    selector: 'my-component'
})
class MyComponent {

    label = useAttribute('label');

    constructor() {
        this.label.set('programmatically set value');
    }
}
```
```html
<my-component #myComponent></my-component>
```

This will output:

```html
<my-component label="programmatically set value"></my-component>
```

## Defined in

[attribute/src/attribute.composable.ts:200](https://github.com/bynaryDE/angular-extensions/blob/300e7e2a61055b2a862201157b9851536d259f80/libs/composables/attribute/src/attribute.composable.ts#L200)
