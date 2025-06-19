# @nick/is/boxed-primitive

## `isBoxedPrimitive`

#### Signature

```ts ignore
function isBoxedPrimitive<T extends BoxedPrimitive>(
  it: T | {} | null | undefined,
): it is T;
```

Checks if a value is a boxed-primitive object, which is an object that was
created by wrapping a primitive value in the `Object()` wrapper function, or by
using the `new` operator with the `String`, `Number`, or `Boolean` constructors
(`Symbol` and `BigInt` do not support the `new` operator).

Boxed primitives are strongly discouraged in JavaScript, as they can lead to all
sorts of unexpected behavior and performance issues. As such, this function -
and the other boxed primitive functions like it - are provided for your
convenience, to help you easily ensure your code is not on the receiving end of
such behavior.

##### Parameters

| Name     | Info                |
| :------- | :------------------ |
| **`it`** | The value to check. |

##### Returns

`true` if the value is a boxed-primitive object; otherwise, `false`.

###### Category

`Boxed Primitives`

#### Examples

```ts
import { isBoxedPrimitive } from "jsr:@nick/is/boxed-primitive";

isBoxedPrimitive(new String("abc")); // true
isBoxedPrimitive(new Number(42)); // true
isBoxedPrimitive(new Boolean(true)); // true

isBoxedPrimitive("abc"); // false
isBoxedPrimitive(42); // false
isBoxedPrimitive(true); // false
```

## `isBoxedPrimitive`

#### Signature

```ts ignore
function isBoxedPrimitive(it: unknown): it is BoxedPrimitive;
```

## `isBoxedPrimitive`

#### Signature

```ts ignore
function isBoxedPrimitive(it: unknown): it is BoxedPrimitive;
```

## `BoxedPrimitive`

#### Signature

```ts ignore
export type BoxedPrimitive = String | Number | Boolean | Symbol | BigInt;
```

Type representing a boxed-primitive object, which is an object created by
wrapping a primitive value in the `Object()` wrapper function, or by using the
`new` operator with the `String`, `Number`, or `Boolean` constructors (`Symbol`
and `BigInt` do not support the `new` operator).

###### Category

`Boxed Primitives`
