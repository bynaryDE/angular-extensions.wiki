# Interface: IUseDirectionalityOptions

[@bynary/composables/observer](../wiki/@bynary.composables.observer).IUseDirectionalityOptions

A set of options for the [useDirectionality](../wiki/@bynary.composables.observer#usedirectionality) composable

## Table of contents

### Properties

- [target](../wiki/@bynary.composables.observer.IUseDirectionalityOptions#target)

## Properties

### target

• `Optional` **target**: [`Element`]( https://developer.mozilla.org/en-US/docs/Web/API/Element )

The target element to bind the directionality to. Defaults to the <html> element.

**`Default Value`**

```ts
document.firstElementChild
```

#### Defined in

[observer/src/directionality.composable.ts:17](https://github.com/bynaryDE/angular-extensions/blob/637c599/libs/composables/observer/src/directionality.composable.ts#L17)
