[@bynary/composables](../wiki/packages) / [@bynary/composables/attribute](../wiki/@bynary.composables.attribute) / IUseBooleanAttributeOptions

# Interface: IUseBooleanAttributeOptions

A set of options for [useBooleanAttribute](../wiki/@bynary.composables.attribute.Function.useBooleanAttribute)

## Extends

- [`IBindBooleanAttributeOptions`](../wiki/@bynary.composables.attribute.Interface.IBindBooleanAttributeOptions)

## Properties

### defaultValue?

> `optional` **defaultValue**: `boolean`

The default value of the attribute, as a fallback, when no initial value has been defined and no value has been assigned in the DOM

#### Examples

```ts
const isDisabled = useBooleanAttribute('disabled', { defaultValue: true });
```
Or with `bindBooleanAttribute`:
```ts
const isDisabled = signal<boolean | undefined>(undefined);
bindBooleanAttribute('disabled', isDisabled, { defaultValue: true });
```
```html
<my-component></my-component>
```

This will output:

```html
<my-component disabled></my-component>
```

```ts
const isDisabled = useBooleanAttribute('disabled', { defaultValue: false });
```
Or with `bindBooleanAttribute`:
```ts
const isDisabled = signal<boolean | undefined>(undefined);
bindBooleanAttribute('disabled', isDisabled, { defaultValue: false });
```
```html
<my-component disabled></my-component>
```

This will output:

```html
<my-component disabled></my-component>
```

#### Inherited from

[`IBindBooleanAttributeOptions`](../wiki/@bynary.composables.attribute.Interface.IBindBooleanAttributeOptions).[`defaultValue`](../wiki/@bynary.composables.attribute.Interface.IBindBooleanAttributeOptions#defaultvalue)

#### Defined in

[attribute/src/boolean-attribute.composable.ts:73](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/attribute/src/boolean-attribute.composable.ts#L73)

***

### initialValue?

> `optional` **initialValue**: `boolean`

The initial value of the attribute, overriding the value assigned in the DOM

#### Example

```ts
const isDisabled = useBooleanAttribute('disabled', { initialValue: false });
```
```html
<my-component #myComponent disabled></my-component>
```

This will output:

```html
<my-component></my-component>
```

#### Defined in

[attribute/src/boolean-attribute.composable.ts:112](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/attribute/src/boolean-attribute.composable.ts#L112)

***

### namespace?

> `optional` **namespace**: `string`

The namespace of the attribute

#### Example

a namespace `xyz` will result in an attribute `xyz:<attribute-name>`:

```ts
const isDisabled = useBooleanAttribute('disabled', { namespace: 'xyz', initialValue: true });
```
Or with `bindBooleanAttribute`:
```ts
const isDisabled = signal(true);
bindBooleanAttribute('disabled', isDisabled, { namespace: 'xyz' });
```

This will output:

```html
<my-component xyz:disabled></my-component>
```

#### Inherited from

[`IBindBooleanAttributeOptions`](../wiki/@bynary.composables.attribute.Interface.IBindBooleanAttributeOptions).[`namespace`](../wiki/@bynary.composables.attribute.Interface.IBindBooleanAttributeOptions#namespace)

#### Defined in

[attribute/src/boolean-attribute.composable.ts:30](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/attribute/src/boolean-attribute.composable.ts#L30)

***

### target?

> `optional` **target**: [`Element`](https://developer.mozilla.org/docs/Web/API/Element)

The target element on which the attribute should be bound. Can be any HTMLElement.

#### Example

```ts
const isDisabled = useBooleanAttribute('disabled', { target: document.body });
```
Or with `bindBooleanAttribute`:
```
const isDisabled = signal<boolean | undefined>(undefined);
bindBooleanAttribute('disabled', isDisabled, { target: document.body });
```

#### Inherited from

[`IBindBooleanAttributeOptions`](../wiki/@bynary.composables.attribute.Interface.IBindBooleanAttributeOptions).[`target`](../wiki/@bynary.composables.attribute.Interface.IBindBooleanAttributeOptions#target)

#### Defined in

[attribute/src/boolean-attribute.composable.ts:88](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/attribute/src/boolean-attribute.composable.ts#L88)
