[@bynary/composables](../wiki/packages) / [@bynary/composables/class](../wiki/@bynary.composables.class) / useClass

# Function: useClass()

> **useClass**(`className`, `options`?): `WritableSignal`\<`boolean`\>

Adds the given class to the host element if set to true.

## Parameters

• **className**: `string`

The name of the class to toggle

• **options?**: [`IUseClassOptions`](../wiki/@bynary.composables.class.Interface.IUseClassOptions)

A set of options

## Returns

`WritableSignal`\<`boolean`\>

## Example

```ts
import { useClass } from '@bynary/composables/class';

@Component({
    selector: 'my-component'
})
class MyComponent {

    isLoading = useClass('loading');
}
```
```html
<my-component></my-component>
```

This will output:

```html
<my-component class="loading"></my-component>
```

## Defined in

[class/src/class.composable.ts:65](https://github.com/bynaryDE/angular-extensions/blob/300e7e2a61055b2a862201157b9851536d259f80/libs/composables/class/src/class.composable.ts#L65)
