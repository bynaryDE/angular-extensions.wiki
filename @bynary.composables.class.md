# Module: @bynary/composables/class

Composables to bind classes on elements.

## Table of contents

### Interfaces

- [IBindModifierGroupOptions](../wiki/@bynary.composables.class.IBindModifierGroupOptions)
- [IBindModifierOptions](../wiki/@bynary.composables.class.IBindModifierOptions)
- [IUseClassOptions](../wiki/@bynary.composables.class.IUseClassOptions)
- [IUseModifierOptions](../wiki/@bynary.composables.class.IUseModifierOptions)

### Type Aliases

- [ClassList](../wiki/@bynary.composables.class#classlist)

### Variables

- [BASE\_CLASS](../wiki/@bynary.composables.class#base_class)

### Functions

- [bindClass](../wiki/@bynary.composables.class#bindclass)
- [bindClasses](../wiki/@bynary.composables.class#bindclasses)
- [bindModifier](../wiki/@bynary.composables.class#bindmodifier)
- [bindModifierGroup](../wiki/@bynary.composables.class#bindmodifiergroup)
- [provideBaseClass](../wiki/@bynary.composables.class#providebaseclass)
- [useClass](../wiki/@bynary.composables.class#useclass)
- [useClasses](../wiki/@bynary.composables.class#useclasses)
- [useModifier](../wiki/@bynary.composables.class#usemodifier)
- [useModifierGroup](../wiki/@bynary.composables.class#usemodifiergroup)

## Type Aliases

### ClassList

Ƭ **ClassList**: `string` \| `string`[]

#### Defined in

[class/src/classes.composable.ts:4](https://github.com/bynaryDE/angular-extensions/blob/ab946e9/libs/composables/class/src/classes.composable.ts#L4)

## Variables

### BASE\_CLASS

• `Const` **BASE\_CLASS**: `InjectionToken`\<`string`\>

Injection token for providing a base CSS class.

#### Defined in

[class/src/provide-base-class.ts:6](https://github.com/bynaryDE/angular-extensions/blob/ab946e9/libs/composables/class/src/provide-base-class.ts#L6)

## Functions

### bindClass

▸ **bindClass**\<`T`\>(`className`, `value`): `T`

Toggles a class on the host element based on the value of a signal. Similar to `useClass`, but accepts a boolean signal as an input instead of creating a new one.
Will return the signal that has been passed in.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Signal`\<`boolean`\> |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `className` | `string` | The name of the class to toggle |
| `value` | `T` | The signal to determine whether the class should be added or removed. When the signal's value is true, the class will be applied. Else it will be removed. |

#### Returns

`T`

**`Example`**

```ts
import { bindClass } from '@bynary/composables/class';

@Component({
    selector: 'my-component'
})
class MyComponent {

    isLoading: Signal<boolean> = signal(false);

    constructor() {
        bindClass('loading', this.isLoading);
    }
}
```
```html
<my-component></my-component>
```

This will output:

```html
<my-component class="loading"></my-component>
```

#### Defined in

[class/src/class.composable.ts:105](https://github.com/bynaryDE/angular-extensions/blob/ab946e9/libs/composables/class/src/class.composable.ts#L105)

___

### bindClasses

▸ **bindClasses**\<`T`\>(`value`): `T`

Binds a set of class to the host element based on the value of a signal. Similar to `useClasses`, but accepts a signal as an input instead of creating a new one.
Will return the signal that has been passed in.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Signal`\<``null`` \| [`ClassList`](../wiki/@bynary.composables.class#classlist)\> |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `T` | The signal whose value should be bound |

#### Returns

`T`

The passed in signal (`value` parameter)

**`Example`**

```ts
import { bindClasses } from '@bynary/composables/class';

@Component({
    selector: 'my-component'
})
class MyComponent {

    classes = signal([ 'foo', 'bar' ]);

    constructor() {
        bindClasses(this.classes);
    }
}
```
```html
<my-component></my-component>
```

This will output:

```html
<my-component class="my-component primary focusable"></my-component>
```

**`Example`**

When the signals value changes, the previous classes will be removed.
```ts
const classes = signal([ 'foo', 'bar' ]);

bindClasses(classes); // <my-component class="foo bar"></my-component>
classes.set([ 'baz' ]); // <my-component class="baz"></my-component>
```

**`Example`**

This method can also be used multiple times to bind different sets of classes to the same element.
Each use of `bindClasses` will handle the addition & removal of classes on its own, allowing to toggle between different sets of classes.

```ts
const classesA = signal([ 'foo', 'bar' ]);
const classesB = signal([ 'x', 'y' ]);

bindClasses(classesA); // <my-component class="foo bar"></my-component>
bindClasses(classesB); // <my-component class="foo bar x y"></my-component>

classesA.set([ 'baz' ]); // <my-component class="baz x y"></my-component>
classesB.set([ 'a', 'b' ]); // <my-component class="baz a b"></my-component>
```

#### Defined in

[class/src/classes.composable.ts:63](https://github.com/bynaryDE/angular-extensions/blob/ab946e9/libs/composables/class/src/classes.composable.ts#L63)

___

### bindModifier

▸ **bindModifier**\<`T`\>(`modifier`, `apply`, `options?`): `T`

Uses the given signal to add or remove the given modifier class on the host element.
A modifier class requires a base class to be set.

To learn more about modifier classes, see [BEM](https://getbem.com/naming/#modifier).

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Signal`\<`boolean`\> |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `modifier` | `string` | The name of the modifier |
| `apply` | `T` | The signal whose value should be bound |
| `options?` | [`IBindModifierOptions`](../wiki/@bynary.composables.class.IBindModifierOptions) | A set of [options](../wiki/@bynary.composables.class.IBindModifierOptions) |

#### Returns

`T`

The passed in signal (`apply` parameter)

**`Example`**

It is recommended to provide the base class via `provideBaseClass`

```ts
import { bindModifier } from '@bynary/composables/class';

@Component({
    selector: 'my-component',
    providers: [
        provideBaseClass('my-component')
    ]
})
class MyComponent {

    isLoading: Signal<boolean> = signal(true);

    constructor() {
        bindModifier('is-loading', this.isLoading);
    }
}
```

This will output:

```html
<my-component class="my-component my-component--is-loading"></my-component>
```

**`Example`**

You can also provide the base class per use via the IBinModifierOptions:

```ts
import { bindModifier } from '@bynary/composables/class';

@Component({
    selector: 'my-component'
})
class MyComponent {

    isLoading: Signal<boolean> = signal(true);

    constructor() {
        bindModifier('is-loading', this.isLoading, { baseClass: 'my-component' });
    }
}
```

This will output:

```html
<my-component class="my-component my-component--is-loading"></my-component>
```

Setting `isLoading` to `false` will remove the modifier class:

```
this.isLoading.set(false); // <my-component class="my-component"></my-component>
```

#### Defined in

[class/src/modifier.composable.ts:112](https://github.com/bynaryDE/angular-extensions/blob/ab946e9/libs/composables/class/src/modifier.composable.ts#L112)

___

### bindModifierGroup

▸ **bindModifierGroup**\<`Modifier`, `T`\>(`modifier`, `options?`): `T`

Binds the value of the given signal to the host element as a modifier class.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Modifier` | extends `undefined` \| ``null`` \| `string` |
| `T` | extends `Signal`\<`Modifier`\> |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `modifier` | `T` | The signal to bind |
| `options?` | [`IBindModifierGroupOptions`](../wiki/@bynary.composables.class.IBindModifierGroupOptions) | A set of [options](../wiki/@bynary.composables.class.IBindModifierGroupOptions) |

#### Returns

`T`

The passed in signal (`modifier` parameter)

**`Example`**

```ts
import { bindModifierGroup } from '@bynary/composables/class';

@Component({
    selector: 'my-component',
    providers: [
        provideBaseClass('my-component')
    ]
})
class MyComponent {

    color = signal('red');

    constructor() {
        bindModifierGroup(this.color);
    }
}
```

This will output:

```html
<my-component class="my-component my-component--red"></my-component>
```

A change of color will change the corresponding modifier class:

```ts
color.set('blue'); // <my-component class="my-component my-component--blue"></my-component>
```

**`Throws`**

Error - If no base class was provided via `options.baseClass` or via `provideBaseClass`

#### Defined in

[class/src/modifier-group.composable.ts:101](https://github.com/bynaryDE/angular-extensions/blob/ab946e9/libs/composables/class/src/modifier-group.composable.ts#L101)

___

### provideBaseClass

▸ **provideBaseClass**(`baseClass`): `Object`

Provide a base CSS class that should be applied to a host.
The base class can be injected using the [BASE_CLASS](../wiki/@bynary.composables.class#base_class) token.
This token will be used by [useModifier](../wiki/@bynary.composables.class#usemodifier) and [useModifierGroup](../wiki/@bynary.composables.class#usemodifiergroup) to generate modifier classes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `baseClass` | `string` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `provide` | `InjectionToken`\<`string`\> |
| `useValue` | `string` |

**`See`**

 - useModifier
 - useModifierGroup

**`Example`**

```ts
@Component({
   selector: 'my-component',
   providers: [
       provideBaseClass('my-component')
   ]
})
class MyComponent {
    baseClass = inject(BASE_CLASS); // 'my-component'
}

@param baseClass - The base class to provide.
@returns A provider for the {@link BASE_CLASS} token.

#### Defined in

[class/src/provide-base-class.ts:31](https://github.com/bynaryDE/angular-extensions/blob/ab946e9/libs/composables/class/src/provide-base-class.ts#L31)

___

### useClass

▸ **useClass**(`className`, `options?`): `WritableSignal`\<`boolean`\>

Adds the given class to the host element if set to true.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `className` | `string` | The name of the class to toggle |
| `options?` | [`IUseClassOptions`](../wiki/@bynary.composables.class.IUseClassOptions) | A set of options |

#### Returns

`WritableSignal`\<`boolean`\>

**`Example`**

```ts
import { useClass } from '@bynary/composables/class';

@Component({
    selector: 'my-component'
})
class MyComponent {

    isLoading = useClass('loading');
}
```
```html
<my-component></my-component>
```

This will output:

```html
<my-component class="loading"></my-component>
```

#### Defined in

[class/src/class.composable.ts:65](https://github.com/bynaryDE/angular-extensions/blob/ab946e9/libs/composables/class/src/class.composable.ts#L65)

___

### useClasses

▸ **useClasses**(`initialValue?`): `WritableSignal`\<`string` \| `string`[]\>

Creates a signal that binds its value as a set of classes on the host element.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `initialValue` | [`ClassList`](../wiki/@bynary.composables.class#classlist) | `[]` | The initial value of the signal |

#### Returns

`WritableSignal`\<`string` \| `string`[]\>

A signal that binds its value as a set of classes on the host element

**`Example`**

Default usage
```ts
import { useClasses } from '@bynary/composables/class';

@Component({
    selector: 'my-component'
})
class MyComponent {

    classes = useClasses(['my-component', 'primary', 'focusable']);
}
```
```html
<my-component #myComponent></my-component>
```

This will output:

```html
<my-component class="my-component primary focusable"></my-component>
```

**`Example`**

String input
You may also pass a string as the initial value. The string will be split by spaces and each part will be added as a class.
Multiple spaces will be ignored.

```ts
const classes = useClasses('my-component primary    focusable');
```

**`Example`**

Programmatically set the value

By changing the value of the signal, you can add / remove classes programmatically.
Each previously set class will be removed and the new classes will be added.
Classes set form somewhere else (e.g. the template) will be untouched, except for ones that are contained in new or previous list.

```ts
import { useClasses } from '@bynary/composables/class';

@Component({
    selector: 'my-component',
    host: {
        class: 'my-component'
    }
})
class MyComponent {

    classes = useClasses('primary focusable'); // <my-component class="my-component primary focusable"></my-component>

    changeClasses() {
        this.classes.set('accent'); // <my-component class="my-component accent"></my-component>
    }
}
```

#### Defined in

[class/src/classes.composable.ts:149](https://github.com/bynaryDE/angular-extensions/blob/ab946e9/libs/composables/class/src/classes.composable.ts#L149)

___

### useModifier

▸ **useModifier**(`modifier`, `options?`): `WritableSignal`\<`boolean`\>

Creates a signal that allows to toggle the given modifier class on the host element.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `modifier` | `string` | The name of the modifier |
| `options?` | [`IUseModifierOptions`](../wiki/@bynary.composables.class.IUseModifierOptions) | A set of [options](../wiki/@bynary.composables.class.IUseModifierOptions) |

#### Returns

`WritableSignal`\<`boolean`\>

A signal that allows to toggle the given modifier class on the host element

#### Defined in

[class/src/modifier.composable.ts:171](https://github.com/bynaryDE/angular-extensions/blob/ab946e9/libs/composables/class/src/modifier.composable.ts#L171)

___

### useModifierGroup

▸ **useModifierGroup**\<`Modifier`\>(`initialValue`, `options?`): `WritableSignal`\<`Modifier`\>

Creates a signal that binds its value as a modifier class on the host element.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Modifier` | extends `undefined` \| ``null`` \| `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `initialValue` | `Modifier` | The initial modifier |
| `options?` | [`IBindModifierGroupOptions`](../wiki/@bynary.composables.class.IBindModifierGroupOptions) | A set of [options](../wiki/@bynary.composables.class.IBindModifierGroupOptions) |

#### Returns

`WritableSignal`\<`Modifier`\>

A signal that binds its value as a modifier class on the host element

**`Example`**

```ts
import { useModifierGroup } from '@bynary/composables/class';

@Component({
    selector: 'my-component',
    providers: [
        provideBaseClass('my-component')
    ]
})
class MyComponent {

    color = useModifierGroup('red');
}
```

This will output:

```html
<my-component class="my-component my-component--red"></my-component>
```

a change of color will change the corresponding modifier class:

```ts
color.set('blue'); // <my-component class="my-component my-component--blue"></my-component>
```

**`Throws`**

Error - If no base class was provided via `options.baseClass` or via `provideBaseClass`

#### Defined in

[class/src/modifier-group.composable.ts:158](https://github.com/bynaryDE/angular-extensions/blob/ab946e9/libs/composables/class/src/modifier-group.composable.ts#L158)
