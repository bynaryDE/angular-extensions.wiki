[@bynary/composables](../wiki/packages) / [@bynary/composables/observer](../wiki/@bynary.composables.observer) / IUseDirectionalityOptions

# Interface: IUseDirectionalityOptions

A set of options for the [useDirectionality](../wiki/@bynary.composables.observer.Function.useDirectionality) composable

## Properties

### target?

> `optional` **target**: [`Element`](https://developer.mozilla.org/docs/Web/API/Element)

The target element to bind the directionality to. Defaults to the <html> element.

#### Default Value

```ts
document.firstElementChild
```

#### Defined in

[observer/src/directionality.composable.ts:16](https://github.com/bynaryDE/angular-extensions/blob/561225efbb51019451599a0545f4666beb215df3/libs/composables/observer/src/directionality.composable.ts#L16)
