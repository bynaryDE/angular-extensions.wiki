[@bynary/composables](../wiki/packages) / [@bynary/composables/class](../wiki/@bynary.composables.class) / bindModifier

# Function: bindModifier()

> **bindModifier**\<`T`\>(`modifier`, `apply`, `options`?): `T`

## Type Parameters

• **T** *extends* `Signal`\<`boolean`\>

## Parameters

• **modifier**: `string`

The name of the modifier

• **apply**: `T`

The signal whose value should be bound

• **options?**: [`IBindModifierOptions`](../wiki/@bynary.composables.class.Interface.IBindModifierOptions)

A set of [options](../wiki/@bynary.composables.class.Interface.IBindModifierOptions)

## Returns

`T`

The passed in signal (`apply` parameter)

## Defined in

[class/src/modifier.composable.ts:112](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/class/src/modifier.composable.ts#L112)
