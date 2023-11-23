# Module: @bynary/composables/attribute

Composables for [NGXS](https://www.ngxs.io/).

**`Example`**

```ts
@Component({
   template: `
     My books:
     <ul>
       <li *ngFor="let book of books()>{{ book }}</li>
     </ul>
    `
})
class BooksComponent {

   // legacy way using an Observable
   @Select(BooksState.books)
   books$: Observable<string[]>;

   // new way using a signal
   books = useSelect(BooksState.books);
}
```

## Table of contents

### Functions

- [useSelect](../wiki/@bynary.composables.attribute#useselect)

## Functions

### useSelect

▸ **useSelect**\<`T`\>(`selector`): `Signal`\<`T`\>

Selects a slice of data from an Store NGXS store.
Uses Store#select internally and converts its observable to a signal.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `selector` | (`state`: `any`, ...`states`: `any`[]) => `T` | The selector function or key |

#### Returns

`Signal`\<`T`\>

A signal holding the selected slice of state

**`Example`**

```ts
@Component({
   template: `
     My books:
     <ul>
       <li *ngFor="let book of books()>{{ book }}</li>
     </ul>
    `
})
class BooksComponent {

   // legacy way using an Observable
   @Select(BooksState.books)
   books$: Observable<string[]>;

   // new way using a signal
   books = useSelect(BooksState.books);
}
```

#### Defined in

[ngxs/src/select.composable.ts:7](https://github.com/bynaryDE/angular-extensions/blob/b35e360/libs/composables/ngxs/src/select.composable.ts#L7)

▸ **useSelect**\<`T`\>(`selector`): `Signal`\<`T`\>

Selects a slice of data from an Store NGXS store.
Uses Store#select internally and converts its observable to a signal.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `selector` | `string` \| `Type`\<`any`\> | The selector function or key |

#### Returns

`Signal`\<`T`\>

A signal holding the selected slice of state

**`Example`**

```ts
@Component({
   template: `
     My books:
     <ul>
       <li *ngFor="let book of books()>{{ book }}</li>
     </ul>
    `
})
class BooksComponent {

   // legacy way using an Observable
   @Select(BooksState.books)
   books$: Observable<string[]>;

   // new way using a signal
   books = useSelect(BooksState.books);
}
```

#### Defined in

[ngxs/src/select.composable.ts:8](https://github.com/bynaryDE/angular-extensions/blob/b35e360/libs/composables/ngxs/src/select.composable.ts#L8)

▸ **useSelect**\<`T`\>(`selector`): `Signal`\<`T`\>

Selects a slice of data from an Store NGXS store.
Uses Store#select internally and converts its observable to a signal.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `selector` | `StateToken`\<`T`\> | The selector function or key |

#### Returns

`Signal`\<`T`\>

A signal holding the selected slice of state

**`Example`**

```ts
@Component({
   template: `
     My books:
     <ul>
       <li *ngFor="let book of books()>{{ book }}</li>
     </ul>
    `
})
class BooksComponent {

   // legacy way using an Observable
   @Select(BooksState.books)
   books$: Observable<string[]>;

   // new way using a signal
   books = useSelect(BooksState.books);
}
```

#### Defined in

[ngxs/src/select.composable.ts:9](https://github.com/bynaryDE/angular-extensions/blob/b35e360/libs/composables/ngxs/src/select.composable.ts#L9)
