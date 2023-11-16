# Module: attribute/src/public-api

## Table of contents

### Interfaces

- [IBindAttributeOptions](../wiki/attribute.src.public-api.IBindAttributeOptions)
- [IBindBooleanAttributeOptions](../wiki/attribute.src.public-api.IBindBooleanAttributeOptions)
- [IUseAttributeOptions](../wiki/attribute.src.public-api.IUseAttributeOptions)
- [IUseBooleanAttributeOptions](../wiki/attribute.src.public-api.IUseBooleanAttributeOptions)

### Functions

- [bindAttribute](../wiki/attribute.src.public-api#bindattribute)
- [bindBooleanAttribute](../wiki/attribute.src.public-api#bindbooleanattribute)
- [useAttribute](../wiki/attribute.src.public-api#useattribute)
- [useBooleanAttribute](../wiki/attribute.src.public-api#usebooleanattribute)

## Functions

### bindAttribute

▸ **bindAttribute**\<`T`\>(`attributeName`, `value`, `options?`): `T`

Binds an attribute to the host element. Similar to `useAttribute`, but accepts a signal as an input instead of creating a new one and won't read the value from the template.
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
| `options?` | [`IBindAttributeOptions`](../wiki/attribute.src.public-api.IBindAttributeOptions) | A set of [options](../wiki/attribute.src.public-api.IBindAttributeOptions) |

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

[attribute/src/attribute.composable.ts:253](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/attribute.composable.ts#L253)

___

### bindBooleanAttribute

▸ **bindBooleanAttribute**\<`T`\>(`attributeName`, `value`, `options?`): `T`

Binds the value of the given signal as a boolean attribute on the host element.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Signal`\<`undefined` \| `boolean`\> |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `attributeName` | `string` | The name of the attribute |
| `value` | `T` | The signal to bind |
| `options?` | [`IBindBooleanAttributeOptions`](../wiki/attribute.src.public-api.IBindBooleanAttributeOptions) | A set of [options](../wiki/attribute.src.public-api.IBindBooleanAttributeOptions) |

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

[attribute/src/boolean-attribute.composable.ts:198](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/boolean-attribute.composable.ts#L198)

___

### useAttribute

▸ **useAttribute**(`attributeName`, `options?`): `WritableSignal`\<`string` \| ``null`` \| `undefined`\>

Creates a signal that binds its value as an attribute on the host element.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `attributeName` | `string` | The name of the attribute |
| `options?` | [`IUseAttributeOptions`](../wiki/attribute.src.public-api.IUseAttributeOptions) | A set of [options](../wiki/attribute.src.public-api.IUseAttributeOptions) |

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

[attribute/src/attribute.composable.ts:203](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/attribute.composable.ts#L203)

___

### useBooleanAttribute

▸ **useBooleanAttribute**(`attributeName`, `options?`): `WritableSignal`\<`undefined` \| `boolean`\>

Creates a signal that binds its value as a boolean attribute on the host element.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `attributeName` | `string` | The name of the attribute |
| `options?` | [`IUseBooleanAttributeOptions`](../wiki/attribute.src.public-api.IUseBooleanAttributeOptions) | A set of [options](../wiki/attribute.src.public-api.IUseBooleanAttributeOptions) |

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

[attribute/src/boolean-attribute.composable.ts:159](https://github.com/bynaryDE/angular-extensions/blob/e63ad47/libs/composables/attribute/src/boolean-attribute.composable.ts#L159)
