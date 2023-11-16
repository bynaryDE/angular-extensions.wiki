# Interface: IUseBooleanAttributeOptions

[attribute/src/public-api](../wiki/attribute.src.public-api).IUseBooleanAttributeOptions

A set of options for [useBooleanAttribute](../wiki/attribute.src.public-api#usebooleanattribute)

## Hierarchy

- [`IBindBooleanAttributeOptions`](../wiki/attribute.src.public-api.IBindBooleanAttributeOptions)

  ↳ **`IUseBooleanAttributeOptions`**

## Table of contents

### Properties

- [defaultValue](../wiki/attribute.src.public-api.IUseBooleanAttributeOptions#defaultvalue)
- [host](../wiki/attribute.src.public-api.IUseBooleanAttributeOptions#host)
- [initialValue](../wiki/attribute.src.public-api.IUseBooleanAttributeOptions#initialvalue)
- [namespace](../wiki/attribute.src.public-api.IUseBooleanAttributeOptions#namespace)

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

[IBindBooleanAttributeOptions](../wiki/attribute.src.public-api.IBindBooleanAttributeOptions).[defaultValue](../wiki/attribute.src.public-api.IBindBooleanAttributeOptions#defaultvalue)

#### Defined in

[attribute/src/boolean-attribute.composable.ts:67](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/boolean-attribute.composable.ts#L67)

___

### host

• `Optional` **host**: [`Element`]( https://developer.mozilla.org/en-US/docs/Web/API/Element )

The host element on which the attribute should be bound. Can be any HTMLElement.

**`Example`**

```ts
const isDisabled = useBooleanAttribute('disabled', { host: document.body });
// or
const isDisabled = signal<boolean | undefined>(undefined);
bindBooleanAttribute('disabled', isDisabled, { host: document.body });
```

#### Inherited from

[IBindBooleanAttributeOptions](../wiki/attribute.src.public-api.IBindBooleanAttributeOptions).[host](../wiki/attribute.src.public-api.IBindBooleanAttributeOptions#host)

#### Defined in

[attribute/src/boolean-attribute.composable.ts:80](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/boolean-attribute.composable.ts#L80)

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

[attribute/src/boolean-attribute.composable.ts:104](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/boolean-attribute.composable.ts#L104)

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

[IBindBooleanAttributeOptions](../wiki/attribute.src.public-api.IBindBooleanAttributeOptions).[namespace](../wiki/attribute.src.public-api.IBindBooleanAttributeOptions#namespace)

#### Defined in

[attribute/src/boolean-attribute.composable.ts:28](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/boolean-attribute.composable.ts#L28)
