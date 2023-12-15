# Module: @bynary/composables/observer

Composables to observe events and changes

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

The possible color schemes

#### Defined in

[observer/src/color-scheme.composable.ts:8](https://github.com/bynaryDE/angular-extensions/blob/993ef83/libs/composables/observer/src/color-scheme.composable.ts#L8)

## Functions

### useBreakpoint

▸ **useBreakpoint**(`breakpoint`): `Signal`\<`boolean`\>

Creates a signal that tracks whether the given breakpoint matches.
Uses the BreakpointObserver under the hood.

#### Parameters

| Name | Type |
| :------ | :------ |
| `breakpoint` | `string` |

#### Returns

`Signal`\<`boolean`\>

**`See`**

https://material.angular.io/cdk/layout/overview#breakpoint-observer

**`Example`**

```ts
const isSmallScreen = useBreakpoint('(max-width: 599px)');
```

**`Example`**

You can also use the predefined breakpoints from Breakpoints:
```ts
const isHandset = useBreakpoint(Breakpoints.Handset);
``

@param breakpoint - The breakpoint to match
@returns A signal holding whether the given breakpoint matches

#### Defined in

[observer/src/breakpoint.composable.ts:26](https://github.com/bynaryDE/angular-extensions/blob/993ef83/libs/composables/observer/src/breakpoint.composable.ts#L26)

___

### useColorScheme

▸ **useColorScheme**\<`CustomColorScheme`\>(`options?`): `Object`

A composable to handle the used color scheme of the app

#### Type parameters

| Name | Type |
| :------ | :------ |
| `CustomColorScheme` | extends [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme) = [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | `IUseColorSchemeOptions`\<`CustomColorScheme`\> | Options for the composable |

#### Returns

`Object`

A set of signals to handle the color scheme
- preferred: The preferred color scheme of the user based on the browser settings
- store: A signal to override the preferred color scheme
- resolved: The resolved color scheme, based on the preferred color scheme and the override. The override will be used if defined, otherwise the preferred color scheme.

| Name | Type |
| :------ | :------ |
| `preferred` | `Signal`\<``null`` \| [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme)\> |
| `resolved` | `Signal`\<``null`` \| [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme)\> |
| `store` | `WritableSignal`\<``null`` \| `CustomColorScheme`\> |

**`Example`**

```ts
// Assuming the user has set the preferred color scheme to 'dark' in the browser settings
const { preferred, store, resolved } = useColorScheme();
preferred(); // 'dark'
store(); // 'dark'
resolved(); // 'dark'

// If the user changes the preferred color scheme to 'light' in the browser settings
preferred(); // 'light'
store(); // 'dark'
resolved(); // 'dark'

// If the user changes the color scheme to 'light' in the app
store('light');
preferred(); // 'light'
store(); // 'light'
resolved(); // 'light' <- will default to preferred

// If the user changes the color scheme to `null` in the app
store(null);
preferred(); // 'light'
store(); // null
resolved(); // 'light' <- will default to preferred
```

#### Defined in

[observer/src/color-scheme.composable.ts:107](https://github.com/bynaryDE/angular-extensions/blob/993ef83/libs/composables/observer/src/color-scheme.composable.ts#L107)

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

A signal holding the current directionality

**`Example`**

```ts
const target = document.firstElementChild; // this is the default target and does not need to be specified in the options
const direction = useDirectionality(); // direction() === 'ltr' | 'rtl'

// If a target is specified, the 'dir' attribute of the target will be updated
direction.set('ltr'); // target.getAttribute('dir') === 'ltr'

// When the directionality changes, the signal will be updated
target.setAttribute('dir', 'rtl'); // direction() === 'rtl'
```

#### Defined in

[observer/src/directionality.composable.ts:50](https://github.com/bynaryDE/angular-extensions/blob/993ef83/libs/composables/observer/src/directionality.composable.ts#L50)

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

A signal holding the last detected event of the given type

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

[observer/src/event.composable.ts:24](https://github.com/bynaryDE/angular-extensions/blob/993ef83/libs/composables/observer/src/event.composable.ts#L24)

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

A signal holding whether the given media query matches

**`See`**

https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia

**`Example`**

```ts
const isPortrait = useMediaQuery('(orientation: portrait)');
```

#### Defined in

[observer/src/media-query.composable.ts:18](https://github.com/bynaryDE/angular-extensions/blob/993ef83/libs/composables/observer/src/media-query.composable.ts#L18)

___

### usePreferredColorScheme

▸ **usePreferredColorScheme**(): `Signal`\<``null`` \| [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme)\>

Returns the preferred color scheme of the browser.
The possible values are
- 'light', if the user has set the preferred color scheme to 'light' in the browser settings
- 'dark', if the user has set the preferred color scheme to 'dark' in the browser settings
- null, if the user has not set a preferred color scheme in the browser settings

#### Returns

`Signal`\<``null`` \| [`ColorScheme`](../wiki/@bynary.composables.observer#colorscheme)\>

A signal holding the preferred color scheme of the browser

**`Example`**

```ts
// e.g. if the user has set the preferred color scheme to 'dark' in the browser settings
const preferred = usePreferredColorScheme(); // preferred() === 'dark';

// If the preferred color scheme changes, the signal will be updated. E.g. if the user changes the preferred color scheme to 'light'
preferred(); // 'light'
```

#### Defined in

[observer/src/color-scheme.composable.ts:57](https://github.com/bynaryDE/angular-extensions/blob/993ef83/libs/composables/observer/src/color-scheme.composable.ts#L57)
