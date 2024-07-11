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

[observer/src/directionality.composable.ts:16](https://github.com/bynaryDE/angular-extensions/blob/f62a652e5902a291f31ea1030594c08ab44a0fe1/libs/composables/observer/src/directionality.composable.ts#L16)
