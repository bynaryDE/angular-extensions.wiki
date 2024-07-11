[@bynary/composables](../wiki/packages) / @bynary/composables/attribute

# @bynary/composables/attribute

Composables to bind attributes on elements.

## Example

```ts
@Component({
   selector: 'my-component',
   template: '<ng-content></ng-content>'
})
class MyButton {
    isDisabled = useBooleanAttribute('disabled');

    constructor() {
        bindAttribute('tab-index', computed(() => this.isDisabled() ? '-1' : '0'));
    }
}
```

## Index

### Interfaces

- [IBindAttributeOptions](../wiki/@bynary.composables.attribute.Interface.IBindAttributeOptions)
- [IBindBooleanAttributeOptions](../wiki/@bynary.composables.attribute.Interface.IBindBooleanAttributeOptions)
- [IUseAttributeOptions](../wiki/@bynary.composables.attribute.Interface.IUseAttributeOptions)
- [IUseBooleanAttributeOptions](../wiki/@bynary.composables.attribute.Interface.IUseBooleanAttributeOptions)

### Functions

- [bindAttribute](../wiki/@bynary.composables.attribute.Function.bindAttribute)
- [bindBooleanAttribute](../wiki/@bynary.composables.attribute.Function.bindBooleanAttribute)
- [useAttribute](../wiki/@bynary.composables.attribute.Function.useAttribute)
- [useBooleanAttribute](../wiki/@bynary.composables.attribute.Function.useBooleanAttribute)
