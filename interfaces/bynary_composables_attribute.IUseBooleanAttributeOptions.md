[@bynary/composables](../README.md) / [Exports](../modules.md) / [@bynary/composables/attribute](../modules/bynary_composables_attribute.md) / IUseBooleanAttributeOptions

# Interface: IUseBooleanAttributeOptions

[@bynary/composables/attribute](../modules/bynary_composables_attribute.md).IUseBooleanAttributeOptions

A set of options for [useBooleanAttribute](../modules/bynary_composables_attribute.md#usebooleanattribute)

## Hierarchy

- [`IBindBooleanAttributeOptions`](bynary_composables_attribute.IBindBooleanAttributeOptions.md)

  ↳ **`IUseBooleanAttributeOptions`**

## Table of contents

### Properties

- [defaultValue](bynary_composables_attribute.IUseBooleanAttributeOptions.md#defaultvalue)
- [initialValue](bynary_composables_attribute.IUseBooleanAttributeOptions.md#initialvalue)
- [namespace](bynary_composables_attribute.IUseBooleanAttributeOptions.md#namespace)
- [target](bynary_composables_attribute.IUseBooleanAttributeOptions.md#target)

## Properties

### defaultValue

• `Optional` **defaultValue**: `boolean`

The default value of the attribute, as a fallback, when no initial value has been defined and no value has been assigned in the DOM

**`Example`**

Applying a default value
```ts
const isDisabled = useBooleanAttribute('disabled', { defaultValue: true });
// or
const isDisabled = signal<boolean | undefined>(undefined);
bindBooleanAttribute('disabled', isDisabled, { defaultValue: true });
```
```html
<my-component></my-component>
```

will result in

```html
<my-component disabled></my-component>
```

**`Example`**

Will not override if a value has been explicitly assigned in the DOM
```ts
const isDisabled = useAttribute('disabled', { defaultValue: false });
// or
const isDisabled = signal<boolean | undefined>(undefined);
bindAttribute('disabled', isDisabled, { defaultValue: false });
```
```html
<my-component disabled></my-component>
```

will result in

```html
<my-component disabled></my-component>
```

#### Inherited from

[IBindBooleanAttributeOptions](bynary_composables_attribute.IBindBooleanAttributeOptions.md).[defaultValue](bynary_composables_attribute.IBindBooleanAttributeOptions.md#defaultvalue)

#### Defined in

[attribute/src/boolean-attribute.composable.ts:67](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/boolean-attribute.composable.ts#L67)

___

### initialValue

• `Optional` **initialValue**: `boolean`

The initial value of the attribute, overriding the value assigned in the DOM

**`Example`**

```ts
const isDisabled = useBooleanAttribute('disabled', { initialValue: false });
```
```html
<my-component #myComponent disabled></my-component>
```

will result in

```html
<my-component></my-component>
```

#### Defined in

[attribute/src/boolean-attribute.composable.ts:104](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/boolean-attribute.composable.ts#L104)

___

### namespace

• `Optional` **namespace**: `string`

The namespace of the attribute

**`Example`**

a namespace `xyz` will result in an attribute `xyz:<attribute-name>`:

```ts
const isDisabled = useBooleanAttribute('disabled', { namespace: 'xyz', initialValue: true });
// or
const isDisabled = signal(true);
bindBooleanAttribute('disabled', isDisabled, { namespace: 'xyz' });
```

will result in

```html
<my-component xyz:disabled></my-component>
```

#### Inherited from

[IBindBooleanAttributeOptions](bynary_composables_attribute.IBindBooleanAttributeOptions.md).[namespace](bynary_composables_attribute.IBindBooleanAttributeOptions.md#namespace)

#### Defined in

[attribute/src/boolean-attribute.composable.ts:28](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/boolean-attribute.composable.ts#L28)

___

### target

• `Optional` **target**: [`Element`]( https://developer.mozilla.org/en-US/docs/Web/API/Element )

The target element on which the attribute should be bound. Can be any HTMLElement.

**`Example`**

```ts
const isDisabled = useBooleanAttribute('disabled', { target: document.body });
// or
const isDisabled = signal<boolean | undefined>(undefined);
bindBooleanAttribute('disabled', isDisabled, { target: document.body });
```

#### Inherited from

[IBindBooleanAttributeOptions](bynary_composables_attribute.IBindBooleanAttributeOptions.md).[target](bynary_composables_attribute.IBindBooleanAttributeOptions.md#target)

#### Defined in

[attribute/src/boolean-attribute.composable.ts:80](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/boolean-attribute.composable.ts#L80)
