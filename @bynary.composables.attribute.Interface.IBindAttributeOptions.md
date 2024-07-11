[@bynary/composables](../wiki/packages) / [@bynary/composables/attribute](../wiki/@bynary.composables.attribute) / IBindAttributeOptions

# Interface: IBindAttributeOptions

A set of options for [bindAttribute](../wiki/@bynary.composables.attribute.Function.bindAttribute)

## Extended by

- [`IUseAttributeOptions`](../wiki/@bynary.composables.attribute.Interface.IUseAttributeOptions)

## Properties

### defaultValue?

> `optional` **defaultValue**: `string`

The default value of the attribute, as a fallback, when no initial value has been defined and no value has been assigned in the DOM

#### Examples

```ts
const label = useAttribute('label', { defaultValue: 'baz' });
```
Or with `bindAttribute`
```ts
const label = signal<string | undefined>(undefined);
bindAttribute('label', label, { defaultValue: 'baz' });
```

Either of the above will output:

```html
<my-component label="baz"></my-component>
```

```ts
const label = useAttribute('label', { defaultValue: 'baz' });
```
Or with `bindAttribute`
```ts
const label = signal<string | undefined>(undefined);
bindAttribute('label', mySignal, { defaultValue: 'baz' });
```

Either of the above will output:

```html
<my-component label="foo"></my-component>
```

#### Defined in

[attribute/src/attribute.composable.ts:65](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/attribute/src/attribute.composable.ts#L65)

***

### namespace?

> `optional` **namespace**: `string`

The namespace of the attribute

#### Example

A namespace `xyz` will result in an attribute `my:<attribute-name>`:

```ts
const label = useAttribute('label', { namespace: 'xyz', initialValue: 'baz' });
```
Or with `bindAttribute`
```ts
const label = signal('baz');
bindAttribute('label', mySignal, { namespace: 'xyz' });
```

Either of the above will output:

```html
<my-component xyz:label="baz"></my-component>
```

#### Defined in

[attribute/src/attribute.composable.ts:28](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/attribute/src/attribute.composable.ts#L28)

***

### target?

> `optional` **target**: [`Element`](https://developer.mozilla.org/docs/Web/API/Element)

The target element on which the attribute should be bound

#### Example

```ts
import { useAttribute } from '@bynary/composables/attribute';

@Component({
    selector: 'my-component'
})
class MyComponent {

    label = useAttribute('label', { target: document.body });
}
```

#### Defined in

[attribute/src/attribute.composable.ts:83](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/attribute/src/attribute.composable.ts#L83)
