[@bynary/composables](../README.md) / [Exports](../modules.md) / @bynary/composables/attribute

# Module: @bynary/composables/attribute

## Table of contents

### Interfaces

- [IBindAttributeOptions](../interfaces/bynary_composables_attribute.IBindAttributeOptions.md)
- [IBindBooleanAttributeOptions](../interfaces/bynary_composables_attribute.IBindBooleanAttributeOptions.md)
- [IUseAttributeOptions](../interfaces/bynary_composables_attribute.IUseAttributeOptions.md)
- [IUseBooleanAttributeOptions](../interfaces/bynary_composables_attribute.IUseBooleanAttributeOptions.md)

### Functions

- [bindAttribute](bynary_composables_attribute.md#bindattribute)
- [bindBooleanAttribute](bynary_composables_attribute.md#bindbooleanattribute)
- [useAttribute](bynary_composables_attribute.md#useattribute)
- [useBooleanAttribute](bynary_composables_attribute.md#usebooleanattribute)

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
| `options?` | [`IBindAttributeOptions`](../interfaces/bynary_composables_attribute.IBindAttributeOptions.md) | A set of [options](../interfaces/bynary_composables_attribute.IBindAttributeOptions.md) |

#### Returns

`T`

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

will result in

```html
<my-component label="label"></my-component>
```

#### Defined in

[attribute/src/attribute.composable.ts:253](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/attribute.composable.ts#L253)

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
| `options?` | [`IBindBooleanAttributeOptions`](../interfaces/bynary_composables_attribute.IBindBooleanAttributeOptions.md) | A set of [options](../interfaces/bynary_composables_attribute.IBindBooleanAttributeOptions.md) |

#### Returns

`T`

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

[attribute/src/boolean-attribute.composable.ts:198](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/boolean-attribute.composable.ts#L198)

___

### useAttribute

▸ **useAttribute**(`attributeName`, `options?`): `WritableSignal`\<`string` \| ``null`` \| `undefined`\>

Creates a signal that binds its value as an attribute on the host element or a different target element.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `attributeName` | `string` | The name of the attribute |
| `options?` | [`IUseAttributeOptions`](../interfaces/bynary_composables_attribute.IUseAttributeOptions.md) | A set of [options](../interfaces/bynary_composables_attribute.IUseAttributeOptions.md) |

#### Returns

`WritableSignal`\<`string` \| ``null`` \| `undefined`\>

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

will result in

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

{{ myComponent.label }}
```

will result in

```html
<my-component label="programmatically set value"></my-component>

programmatically set value
```

#### Defined in

[attribute/src/attribute.composable.ts:203](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/attribute.composable.ts#L203)

___

### useBooleanAttribute

▸ **useBooleanAttribute**(`attributeName`, `options?`): `WritableSignal`\<`undefined` \| `boolean`\>

Creates a signal that binds its value as a boolean attribute on the host element or a different target element.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `attributeName` | `string` | The name of the attribute |
| `options?` | [`IUseBooleanAttributeOptions`](../interfaces/bynary_composables_attribute.IUseBooleanAttributeOptions.md) | A set of [options](../interfaces/bynary_composables_attribute.IUseBooleanAttributeOptions.md) |

#### Returns

`WritableSignal`\<`undefined` \| `boolean`\>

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

[attribute/src/boolean-attribute.composable.ts:159](https://github.com/bynaryDE/angular-extensions/blob/fe0b7cf/libs/composables/attribute/src/boolean-attribute.composable.ts#L159)
