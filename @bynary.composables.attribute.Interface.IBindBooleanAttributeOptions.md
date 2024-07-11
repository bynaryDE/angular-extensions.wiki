[@bynary/composables](../wiki/packages) / [@bynary/composables/attribute](../wiki/@bynary.composables.attribute) / IBindBooleanAttributeOptions

# Interface: IBindBooleanAttributeOptions

A set of options for [bindBooleanAttribute](../wiki/@bynary.composables.attribute.Function.bindBooleanAttribute)

## Extended by

- [`IUseBooleanAttributeOptions`](../wiki/@bynary.composables.attribute.Interface.IUseBooleanAttributeOptions)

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

#### Defined in

[attribute/src/boolean-attribute.composable.ts:73](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/attribute/src/boolean-attribute.composable.ts#L73)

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

#### Defined in

[attribute/src/boolean-attribute.composable.ts:88](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/attribute/src/boolean-attribute.composable.ts#L88)
