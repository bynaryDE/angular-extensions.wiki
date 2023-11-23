# Interface: IBindAttributeOptions

[@bynary/composables/attribute](../wiki/@bynary.composables.attribute).IBindAttributeOptions

A set of options for [bindAttribute](../wiki/@bynary.composables.attribute#bindattribute)

## Hierarchy

- **`IBindAttributeOptions`**

  ↳ [`IUseAttributeOptions`](../wiki/@bynary.composables.attribute.IUseAttributeOptions)

## Table of contents

### Properties

- [defaultValue](../wiki/@bynary.composables.attribute.IBindAttributeOptions#defaultvalue)
- [namespace](../wiki/@bynary.composables.attribute.IBindAttributeOptions#namespace)
- [target](../wiki/@bynary.composables.attribute.IBindAttributeOptions#target)

## Properties

### defaultValue

• `Optional` **defaultValue**: `string`

The default value of the attribute, as a fallback, when no initial value has been defined and no value has been assigned in the DOM

**`Example`**

Applying a default value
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

**`Example`**

Will not override if a value has been explicitly assigned in the DOM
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

[attribute/src/attribute.composable.ts:65](https://github.com/bynaryDE/angular-extensions/blob/0c101dd/libs/composables/attribute/src/attribute.composable.ts#L65)

___

### namespace

• `Optional` **namespace**: `string`

The namespace of the attribute

**`Example`**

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

[attribute/src/attribute.composable.ts:28](https://github.com/bynaryDE/angular-extensions/blob/0c101dd/libs/composables/attribute/src/attribute.composable.ts#L28)

___

### target

• `Optional` **target**: [`Element`]( https://developer.mozilla.org/en-US/docs/Web/API/Element )

The target element on which the attribute should be bound

**`Example`**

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

[attribute/src/attribute.composable.ts:83](https://github.com/bynaryDE/angular-extensions/blob/0c101dd/libs/composables/attribute/src/attribute.composable.ts#L83)
