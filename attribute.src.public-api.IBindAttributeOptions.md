# Interface: IBindAttributeOptions

[attribute/src/public-api](../wiki/attribute.src.public-api).IBindAttributeOptions

A set of options for [bindAttribute](../wiki/attribute.src.public-api#bindattribute)

## Hierarchy

- **`IBindAttributeOptions`**

  ↳ [`IUseAttributeOptions`](../wiki/attribute.src.public-api.IUseAttributeOptions)

## Table of contents

### Properties

- [defaultValue](../wiki/attribute.src.public-api.IBindAttributeOptions#defaultvalue)
- [host](../wiki/attribute.src.public-api.IBindAttributeOptions#host)
- [namespace](../wiki/attribute.src.public-api.IBindAttributeOptions#namespace)

## Properties

### defaultValue

• `Optional` **defaultValue**: `string`

The default value of the attribute, as a fallback, when no initial value has been defined and no value has been assigned in the DOM

**`Example`**

Applying a default value
```ts
const label = useAttribute('label', { defaultValue: 'baz' });
// or
const label = signal<string | undefined>(undefined);
bindAttribute('label', label, { defaultValue: 'baz' });
```
```html
<my-component></my-component>
```

will result in

```html
<my-component label="baz"></my-component>
```

**`Example`**

Will not override if a value has been explicitly assigned in the DOM
```ts
const label = useAttribute('label', { defaultValue: 'baz' });
// or
const label = signal<string | undefined>(undefined);
bindAttribute('label', mySignal, { defaultValue: 'baz' });
```
```html
<my-component label="foo"></my-component>
```

will result in

```html
<my-component label="foo"></my-component>
```

#### Defined in

[attribute/src/attribute.composable.ts:65](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/attribute.composable.ts#L65)

___

### host

• `Optional` **host**: [`Element`]( https://developer.mozilla.org/en-US/docs/Web/API/Element )

The host element on which the attribute should be bound

**`Example`**

```ts
import { useAttribute } from '@bynary/composables/attribute';

@Component({
    selector: 'my-component'
})
class MyComponent {

    label = useAttribute('label', { host: document.body });
}
```

#### Defined in

[attribute/src/attribute.composable.ts:83](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/attribute.composable.ts#L83)

___

### namespace

• `Optional` **namespace**: `string`

The namespace of the attribute

**`Example`**

a namespace `xyz` will result in an attribute `my:<attribute-name>`:

```ts
const label = useAttribute('label', { namespace: 'xyz', initialValue: 'baz' });
// or
const label = signal('baz');
bindAttribute('label', mySignal, { namespace: 'xyz' });
```

will result in

```html
<my-component xyz:label="baz"></my-component>
```

#### Defined in

[attribute/src/attribute.composable.ts:26](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/attribute.composable.ts#L26)
