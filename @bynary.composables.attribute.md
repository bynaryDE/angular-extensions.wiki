# Module: @bynary/composables/attribute

Composables to bind attributes on elements.

**`Example`**

```ts
@Component({
   selector: 'my-component',
   template: '<ng-content></ng-content>'
})
class MyButton {
    isDisabled = useBooleanAttribute('disabled');

    constructor() {
        bindAttribute('tab-index', computed(() => this.isDisabled() ? '-1' : '0'));
    }
}
```

## Table of contents

### Interfaces

- [IBindAttributeOptions](../wiki/@bynary.composables.attribute.IBindAttributeOptions)
- [IBindBooleanAttributeOptions](../wiki/@bynary.composables.attribute.IBindBooleanAttributeOptions)
- [IUseAttributeOptions](../wiki/@bynary.composables.attribute.IUseAttributeOptions)
- [IUseBooleanAttributeOptions](../wiki/@bynary.composables.attribute.IUseBooleanAttributeOptions)

### Functions

- [bindAttribute](../wiki/@bynary.composables.attribute#bindattribute)
- [bindBooleanAttribute](../wiki/@bynary.composables.attribute#bindbooleanattribute)
- [useAttribute](../wiki/@bynary.composables.attribute#useattribute)
- [useBooleanAttribute](../wiki/@bynary.composables.attribute#usebooleanattribute)

## Functions

### bindAttribute

▸ **bindAttribute**\<`T`\>(`attributeName`, `value`, `options?`): `T`

Binds an attribute to the host element or a different target element. Similar to `useAttribute`, but accepts a signal as an input instead of creating a new one and won't read the value from the template.
Will return the signal that has been passed in.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Signal`\<`undefined` \| ``null`` \| `string`\> |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `attributeName` | `string` | The name of the attribute |
| `value` | `T` | The signal whose value should be bound |
| `options?` | [`IBindAttributeOptions`](../wiki/@bynary.composables.attribute.IBindAttributeOptions) | A set of [options](../wiki/@bynary.composables.attribute.IBindAttributeOptions) |

#### Returns

`T`

The passed in signal (`value` parameter)

**`Example`**

```ts
import { bindAttribute } from '@bynary/composables/attribute';

@Component({
    selector: 'my-component'
})
class MyComponent {

    label = signal('foo');

    constructor() {
        bindAttribute('label', this.label);
    }
}
```

This will output:

```html
<my-component label="label"></my-component>
```

#### Defined in

[attribute/src/attribute.composable.ts:247](https://github.com/bynaryDE/angular-extensions/blob/948e83e/libs/composables/attribute/src/attribute.composable.ts#L247)

___

### bindBooleanAttribute

▸ **bindBooleanAttribute**\<`T`\>(`attributeName`, `value`, `options?`): `T`

Binds the value of the given signal as a boolean attribute on the host element or a different target element.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Signal`\<`undefined` \| `boolean`\> |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `attributeName` | `string` | The name of the attribute |
| `value` | `T` | The signal to bind |
| `options?` | [`IBindBooleanAttributeOptions`](../wiki/@bynary.composables.attribute.IBindBooleanAttributeOptions) | A set of [options](../wiki/@bynary.composables.attribute.IBindBooleanAttributeOptions) |

#### Returns

`T`

The passed in signal (`value` parameter)

**`Example`**

```ts
import { bindBooleanAttribute } from '@bynary/composables/attribute';

@Component({
    selector: 'my-component'
})
class MyComponent {

    isDisabled = signal(false);

    constructor() {
        bindBooleanAttribute('disabled', this.isDisabled);
    }
}
```

#### Defined in

[attribute/src/boolean-attribute.composable.ts:214](https://github.com/bynaryDE/angular-extensions/blob/948e83e/libs/composables/attribute/src/boolean-attribute.composable.ts#L214)

___

### useAttribute

▸ **useAttribute**(`attributeName`, `options?`): `WritableSignal`\<`string` \| ``null`` \| `undefined`\>

Creates a signal that binds its value as an attribute on the host element or a different target element.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `attributeName` | `string` | The name of the attribute |
| `options?` | [`IUseAttributeOptions`](../wiki/@bynary.composables.attribute.IUseAttributeOptions) | A set of [options](../wiki/@bynary.composables.attribute.IUseAttributeOptions) |

#### Returns

`WritableSignal`\<`string` \| ``null`` \| `undefined`\>

A signal holding the value of the attribute

**`Example`**

Default usage

By default, this composable will read the value of the attribute from the usage in the template

```ts
import { useAttribute } from '@bynary/composables/attribute';

@Component({
    selector: 'my-component'
})
class MyComponent {

    label = useAttribute('label');
}
```
```html
<my-component #myComponent label="foo"></my-component>
```

This will output:

```html
<my-component label="foo"></my-component>
```

**`Example`**

Programmatically setting the value

You can also change the value of the attribute programmatically by using the returned signal:

```ts
import { useAttribute } from '@bynary/composables/attribute';

@Component({
    selector: 'my-component'
})
class MyComponent {

    label = useAttribute('label');

    constructor() {
        this.label.set('programmatically set value');
    }
}
```
```html
<my-component #myComponent></my-component>
```

This will output:

```html
<my-component label="programmatically set value"></my-component>
```

#### Defined in

[attribute/src/attribute.composable.ts:200](https://github.com/bynaryDE/angular-extensions/blob/948e83e/libs/composables/attribute/src/attribute.composable.ts#L200)

___

### useBooleanAttribute

▸ **useBooleanAttribute**(`attributeName`, `options?`): `WritableSignal`\<`undefined` \| `boolean`\>

Creates a signal that binds its value as a boolean attribute on the host element or a different target element.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `attributeName` | `string` | The name of the attribute |
| `options?` | [`IUseBooleanAttributeOptions`](../wiki/@bynary.composables.attribute.IUseBooleanAttributeOptions) | A set of [options](../wiki/@bynary.composables.attribute.IUseBooleanAttributeOptions) |

#### Returns

`WritableSignal`\<`undefined` \| `boolean`\>

A signal holding the current value of the attribute as a boolean

**`Example`**

```ts
import { useBooleanAttribute } from '@bynary/composables/attribute';

@Component({
    selector: 'my-component'
})
class MyComponent {

    isDisabled = useBooleanAttribute('disabled');
}
```

#### Defined in

[attribute/src/boolean-attribute.composable.ts:174](https://github.com/bynaryDE/angular-extensions/blob/948e83e/libs/composables/attribute/src/boolean-attribute.composable.ts#L174)
