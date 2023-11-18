# Module: @bynary/composables/observer

## Table of contents

### Interfaces

- [IUseDirectionalityOptions](../wiki/@bynary.composables.observer.IUseDirectionalityOptions)

### Type Aliases

- [ColorScheme](../wiki/@bynary.composables.observer#colorscheme)

### Functions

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

[observer/src/color-scheme.composable.ts:5](https://github.com/bynaryDE/angular-extensions/blob/d6744b8/libs/composables/observer/src/color-scheme.composable.ts#L5)

## Functions

### useBreakpoint

▸ **useBreakpoint**(`breakpoint`): `Signal`\<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `breakpoint` | `string` |

#### Returns

`Signal`\<`boolean`\>

#### Defined in

[observer/src/breakpoint.composable.ts:6](https://github.com/bynaryDE/angular-extensions/blob/d6744b8/libs/composables/observer/src/breakpoint.composable.ts#L6)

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

[observer/src/color-scheme.composable.ts:44](https://github.com/bynaryDE/angular-extensions/blob/d6744b8/libs/composables/observer/src/color-scheme.composable.ts#L44)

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

[observer/src/directionality.composable.ts:35](https://github.com/bynaryDE/angular-extensions/blob/d6744b8/libs/composables/observer/src/directionality.composable.ts#L35)

___

### useEvent

▸ **useEvent**\<`Target`, `Name`\>(`eventName`, `target?`, `options?`): `Signal`\<`undefined` \| `EventType`\<`Target`, `Name`\>\>

Creates a signal that listens for events on the given target and holds the last corresponding event.
By default, the target is the ElementRef#nativeElement native element of the current component.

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

**`Example`**

```ts
const mouseMove = useEvent('mousemove');
```

**`Example`**

You can also pass a custom target to listen on:
```ts
const mouseEnter = useEvent('mouseenter', myChildElement);
```

#### Defined in

[observer/src/event.composable.ts:24](https://github.com/bynaryDE/angular-extensions/blob/d6744b8/libs/composables/observer/src/event.composable.ts#L24)

___

### useMediaQuery

▸ **useMediaQuery**(`query`): `Signal`\<`boolean`\>

Returns a signal that tracks whether the given media query matches.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `query` | `string` | The media query to match |

#### Returns

`Signal`\<`boolean`\>

**`See`**

https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia

**`Example`**

```ts
const isPortrait = useMediaQuery('(orientation: portrait)');
```

#### Defined in

[observer/src/media-query.composable.ts:17](https://github.com/bynaryDE/angular-extensions/blob/d6744b8/libs/composables/observer/src/media-query.composable.ts#L17)

___

### usePreferredColorScheme

▸ **usePreferredColorScheme**(): `Signal`\<``null`` \| [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme)\>

Returns the preferred color scheme of the user

#### Returns

`Signal`\<``null`` \| [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme)\>

#### Defined in

[observer/src/color-scheme.composable.ts:20](https://github.com/bynaryDE/angular-extensions/blob/d6744b8/libs/composables/observer/src/color-scheme.composable.ts#L20)
