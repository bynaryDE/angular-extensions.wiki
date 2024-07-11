[@bynary/composables](../wiki/packages) / [@bynary/composables/attribute](../wiki/@bynary.composables.attribute) / bindAttribute

# Function: bindAttribute()

> **bindAttribute**\<`T`\>(`attributeName`, `value`, `options`?): `T`

## Type Parameters

• **T** *extends* `Signal`\<`undefined` \| `null` \| `string`\>

## Parameters

• **attributeName**: `string`

The name of the attribute

• **value**: `T`

The signal whose value should be bound

• **options?**: [`IBindAttributeOptions`](../wiki/@bynary.composables.attribute.Interface.IBindAttributeOptions)

A set of [options](../wiki/@bynary.composables.attribute.Interface.IBindAttributeOptions)

## Returns

`T`

The passed in signal (`value` parameter)

## Defined in

[attribute/src/attribute.composable.ts:247](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/attribute/src/attribute.composable.ts#L247)
