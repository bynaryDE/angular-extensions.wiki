# Interface: IUseAttributeOptions

[attribute/src/public-api](../wiki/attribute.src.public-api).IUseAttributeOptions

A set of options for [useAttribute](../wiki/attribute.src.public-api#useattribute)

## Hierarchy

- [`IBindAttributeOptions`](../wiki/attribute.src.public-api.IBindAttributeOptions)

  ↳ **`IUseAttributeOptions`**

## Table of contents

### Properties

- [defaultValue](../wiki/attribute.src.public-api.IUseAttributeOptions#defaultvalue)
- [host](../wiki/attribute.src.public-api.IUseAttributeOptions#host)
- [initialValue](../wiki/attribute.src.public-api.IUseAttributeOptions#initialvalue)
- [namespace](../wiki/attribute.src.public-api.IUseAttributeOptions#namespace)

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

#### Inherited from

[IBindAttributeOptions](../wiki/attribute.src.public-api.IBindAttributeOptions).[defaultValue](../wiki/attribute.src.public-api.IBindAttributeOptions#defaultvalue)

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

#### Inherited from

[IBindAttributeOptions](../wiki/attribute.src.public-api.IBindAttributeOptions).[host](../wiki/attribute.src.public-api.IBindAttributeOptions#host)

#### Defined in

[attribute/src/attribute.composable.ts:83](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/attribute.composable.ts#L83)

___

### initialValue

• `Optional` **initialValue**: ``null`` \| `string`

The initial value of the attribute, overriding the value assigned in the DOM

**`Example`**

```ts
const label = useAttribute('label', { initialValue: 'bar' });
```

```html
<my-component #myComponent label="foo"></my-component>
```

will result in

```html
<my-component label="bar"></my-component>
```

#### Defined in

[attribute/src/attribute.composable.ts:109](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/attribute.composable.ts#L109)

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

#### Inherited from

[IBindAttributeOptions](../wiki/attribute.src.public-api.IBindAttributeOptions).[namespace](../wiki/attribute.src.public-api.IBindAttributeOptions#namespace)

#### Defined in

[attribute/src/attribute.composable.ts:26](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/attribute.composable.ts#L26)
