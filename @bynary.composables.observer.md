# Module: @bynary/composables/observer

## Table of contents

### Interfaces

- [IUseDirectionalityOptions](../wiki/@bynary.composables.observer.IUseDirectionalityOptions)

### Type Aliases

- [ColorScheme](../wiki/@bynary.composables.observer#colorscheme)

### Functions

- [useActivate](../wiki/@bynary.composables.observer#useactivate)
- [useActivateSignal](../wiki/@bynary.composables.observer#useactivatesignal)
- [useBreakpoint](../wiki/@bynary.composables.observer#usebreakpoint)
- [useColorScheme](../wiki/@bynary.composables.observer#usecolorscheme)
- [useDirectionality](../wiki/@bynary.composables.observer#usedirectionality)
- [useEvent](../wiki/@bynary.composables.observer#useevent)
- [useMediaQuery](../wiki/@bynary.composables.observer#usemediaquery)
- [usePreferredColorScheme](../wiki/@bynary.composables.observer#usepreferredcolorscheme)

## Type Aliases

### ColorScheme

Ƭ **ColorScheme**: ``"light"`` \| ``"dark"``

#### Defined in

[observer/src/color-scheme.composable.ts:5](https://github.com/bynaryDE/angular-extensions/blob/9fc5632/libs/composables/observer/src/color-scheme.composable.ts#L5)

## Functions

### useActivate

▸ **useActivate**(`options`): `Observable`\<[`PointerEvent`]( https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent ) \| [`KeyboardEvent`]( https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent )\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `IUseActivateOptions` |

#### Returns

`Observable`\<[`PointerEvent`]( https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent ) \| [`KeyboardEvent`]( https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent )\>

#### Defined in

[observer/src/activate.composable.ts:11](https://github.com/bynaryDE/angular-extensions/blob/9fc5632/libs/composables/observer/src/activate.composable.ts#L11)

___

### useActivateSignal

▸ **useActivateSignal**(`options`): `Signal`\<`undefined` \| [`Event`]( https://developer.mozilla.org/en-US/docs/Web/API/Event )\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `IUseActivateOptions` |

#### Returns

`Signal`\<`undefined` \| [`Event`]( https://developer.mozilla.org/en-US/docs/Web/API/Event )\>

#### Defined in

[observer/src/activate.composable.ts:22](https://github.com/bynaryDE/angular-extensions/blob/9fc5632/libs/composables/observer/src/activate.composable.ts#L22)

___

### useBreakpoint

▸ **useBreakpoint**(`breakpoint`): `Signal`\<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `breakpoint` | `string` |

#### Returns

`Signal`\<`boolean`\>

#### Defined in

[observer/src/breakpoint.composable.ts:6](https://github.com/bynaryDE/angular-extensions/blob/9fc5632/libs/composables/observer/src/breakpoint.composable.ts#L6)

___

### useColorScheme

▸ **useColorScheme**(`options?`): `Object`

A composable to handle the used color scheme of the app

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | `IUsePreferredColorSchemeOptions` | Options for the composable |

#### Returns

`Object`

A set of signals to handle the color scheme
- preferred: The preferred color scheme of the user based on the browser settings
- store: A signal to override the preferred color scheme
- resolved: The resolved color scheme, based on the preferred color scheme and the override

| Name | Type |
| :------ | :------ |
| `preferred` | `Signal`\<``null`` \| [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme)\> |
| `resolved` | `Signal`\<``null`` \| [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme)\> |
| `store` | `WritableSignal`\<``null`` \| [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme)\> |

#### Defined in

[observer/src/color-scheme.composable.ts:44](https://github.com/bynaryDE/angular-extensions/blob/9fc5632/libs/composables/observer/src/color-scheme.composable.ts#L44)

___

### useDirectionality

▸ **useDirectionality**(`options?`): `WritableSignal`\<`Direction`\>

Creates a signal that emits the current directionality

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | [`IUseDirectionalityOptions`](../wiki/@bynary.composables.observer.IUseDirectionalityOptions) | A set of [options](../wiki/@bynary.composables.observer.IUseDirectionalityOptions) |

#### Returns

`WritableSignal`\<`Direction`\>

#### Defined in

[observer/src/directionality.composable.ts:25](https://github.com/bynaryDE/angular-extensions/blob/9fc5632/libs/composables/observer/src/directionality.composable.ts#L25)

___

### useEvent

▸ **useEvent**\<`Target`, `Name`\>(`eventName`, `target?`, `options?`): `Signal`\<`undefined` \| `EventType`\<`Target`, `Name`\>\>

Creates a signal that emits events from the given target

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Target` | extends [`EventTarget`]( https://developer.mozilla.org/en-US/docs/Web/API/EventTarget ) |
| `Name` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `Name` | The name of the event |
| `target` | `Target` | The target to listen events on |
| `options?` | `AddEventListenerOptions` | A set of options for adding the event listener (as used in EventTarget#addEventListener) |

#### Returns

`Signal`\<`undefined` \| `EventType`\<`Target`, `Name`\>\>

#### Defined in

[observer/src/event.composable.ts:12](https://github.com/bynaryDE/angular-extensions/blob/9fc5632/libs/composables/observer/src/event.composable.ts#L12)

___

### useMediaQuery

▸ **useMediaQuery**(`query`): `Signal`\<`boolean`\>

Returns a signal that emits when the given media query matches

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `query` | `string` | The media query to match |

#### Returns

`Signal`\<`boolean`\>

#### Defined in

[observer/src/media-query.composable.ts:10](https://github.com/bynaryDE/angular-extensions/blob/9fc5632/libs/composables/observer/src/media-query.composable.ts#L10)

___

### usePreferredColorScheme

▸ **usePreferredColorScheme**(): `Signal`\<``null`` \| [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme)\>

Returns the preferred color scheme of the user

#### Returns

`Signal`\<``null`` \| [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme)\>

#### Defined in

[observer/src/color-scheme.composable.ts:20](https://github.com/bynaryDE/angular-extensions/blob/9fc5632/libs/composables/observer/src/color-scheme.composable.ts#L20)
