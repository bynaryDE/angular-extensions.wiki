[@bynary/composables](../wiki/packages) / [@bynary/composables/class](../wiki/@bynary.composables.class) / provideBaseClass

# Function: provideBaseClass()

> **provideBaseClass**(`baseClass`): `object`

Provide a base CSS class that should be applied to a host.
The base class can be injected using the [BASE_CLASS](../wiki/@bynary.composables.class.Variable.BASE_CLASS) token.
This token will be used by [useModifier](../wiki/@bynary.composables.class.Function.useModifier) and [useModifierGroup](../wiki/@bynary.composables.class.Function.useModifierGroup) to generate modifier classes.

## Parameters

• **baseClass**: `string`

## Returns

`object`

### provide

> **provide**: `InjectionToken`\<`string`\> = `BASE_CLASS`

### useValue

> **useValue**: `string` = `baseClass`

## See

 - useModifier
 - useModifierGroup

## Example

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

## Defined in

[class/src/provide-base-class.ts:31](https://github.com/bynaryDE/angular-extensions/blob/300e7e2a61055b2a862201157b9851536d259f80/libs/composables/class/src/provide-base-class.ts#L31)
