[@bynary/composables](../README.md) / [Exports](../modules.md) / [@bynary/composables/attribute](../modules/bynary_composables_attribute.md) / IUseAttributeOptions

# Interface: IUseAttributeOptions

[@bynary/composables/attribute](../modules/bynary_composables_attribute.md).IUseAttributeOptions

A set of options for [useAttribute](../modules/bynary_composables_attribute.md#useattribute)

## Hierarchy

- [`IBindAttributeOptions`](bynary_composables_attribute.IBindAttributeOptions.md)

  ↳ **`IUseAttributeOptions`**

## Table of contents

### Properties

- [defaultValue](bynary_composables_attribute.IUseAttributeOptions.md#defaultvalue)
- [initialValue](bynary_composables_attribute.IUseAttributeOptions.md#initialvalue)
- [namespace](bynary_composables_attribute.IUseAttributeOptions.md#namespace)
- [target](bynary_composables_attribute.IUseAttributeOptions.md#target)

## Properties

### defaultValue

• `Optional` **defaultValue**: `string`

The default value of the attribute, as a fallback, when no initial value has been defined and no value has been assigned in the DOM

**`Example`**

Applying a default value
```ts
const label = useAttribute('label', { defaultValue: 'baz' });
```
or
```ts
const label = signal<string | undefined>(undefined);
bindAttribute('label', label, { defaultValue: 'baz' });
```

will result in

```html
<my-component label="baz"></my-component>
```

**`Example`**

Will not override if a value has been explicitly assigned in the DOM
```ts
const label = useAttribute('label', { defaultValue: 'baz' });
```
or
```ts
const label = signal<string | undefined>(undefined);
bindAttribute('label', mySignal, { defaultValue: 'baz' });
```

will result in

```html
<my-component label="foo"></my-component>
```

#### Inherited from

[IBindAttributeOptions](bynary_composables_attribute.IBindAttributeOptions.md).[defaultValue](bynary_composables_attribute.IBindAttributeOptions.md#defaultvalue)

#### Defined in

[attribute/src/attribute.composable.ts:65](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/attribute.composable.ts#L65)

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

[attribute/src/attribute.composable.ts:109](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/attribute.composable.ts#L109)

___

### namespace

• `Optional` **namespace**: `string`

The namespace of the attribute

**`Example`**

a namespace `xyz` will result in an attribute `my:<attribute-name>`:

```ts
const label = useAttribute('label', { namespace: 'xyz', initialValue: 'baz' });
```
or
```ts
const label = signal('baz');
bindAttribute('label', mySignal, { namespace: 'xyz' });
```

will result in

```html
<my-component xyz:label="baz"></my-component>
```

#### Inherited from

[IBindAttributeOptions](bynary_composables_attribute.IBindAttributeOptions.md).[namespace](bynary_composables_attribute.IBindAttributeOptions.md#namespace)

#### Defined in

[attribute/src/attribute.composable.ts:28](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/attribute.composable.ts#L28)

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

#### Inherited from

[IBindAttributeOptions](bynary_composables_attribute.IBindAttributeOptions.md).[target](bynary_composables_attribute.IBindAttributeOptions.md#target)

#### Defined in

[attribute/src/attribute.composable.ts:83](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/attribute.composable.ts#L83)
