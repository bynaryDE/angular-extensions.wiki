[@bynary/composables](../wiki/packages) / [@bynary/composables/class](../wiki/@bynary.composables.class) / useModifierGroup

# Function: useModifierGroup()

> **useModifierGroup**\<`Modifier`\>(`initialValue`, `options`?): `WritableSignal`\<`Modifier`\>

## Type Parameters

• **Modifier** *extends* `undefined` \| `null` \| `string`

## Parameters

• **initialValue**: `Modifier`

The initial modifier

• **options?**: [`IBindModifierGroupOptions`](../wiki/@bynary.composables.class.Interface.IBindModifierGroupOptions)

A set of [options](../wiki/@bynary.composables.class.Interface.IBindModifierGroupOptions)

## Returns

`WritableSignal`\<`Modifier`\>

A signal that binds its value as a modifier class on the host element

## Defined in

[class/src/modifier-group.composable.ts:158](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/class/src/modifier-group.composable.ts#L158)
