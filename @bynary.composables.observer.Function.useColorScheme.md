[@bynary/composables](../wiki/packages) / [@bynary/composables/observer](../wiki/@bynary.composables.observer) / useColorScheme

# Function: useColorScheme()

> **useColorScheme**\<`CustomColorScheme`\>(`options`?): `object`

## Type Parameters

• **CustomColorScheme** *extends* [`ColorScheme`](../wiki/@bynary.composables.observer.TypeAlias.ColorScheme) = [`ColorScheme`](../wiki/@bynary.composables.observer.TypeAlias.ColorScheme)

## Parameters

• **options?**: `IUseColorSchemeOptions`\<`CustomColorScheme`\>

Options for the composable

## Returns

`object`

A set of signals to handle the color scheme
- preferred: The preferred color scheme of the user based on the browser settings
- store: A signal to override the preferred color scheme
- resolved: The resolved color scheme, based on the preferred color scheme and the override. The override will be used if defined, otherwise the preferred color scheme.

### preferred

> **preferred**: `Signal`\<`null` \| [`ColorScheme`](../wiki/@bynary.composables.observer.TypeAlias.ColorScheme)\>

### resolved

> **resolved**: `Signal`\<`null` \| [`ColorScheme`](../wiki/@bynary.composables.observer.TypeAlias.ColorScheme)\>

### store

> **store**: `WritableSignal`\<`null` \| `CustomColorScheme`\>

## Defined in

[observer/src/color-scheme.composable.ts:112](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/observer/src/color-scheme.composable.ts#L112)
