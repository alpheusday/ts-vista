[ts-vista](../README.md) / Omit

# Type Alias: Omit\<T, K\>

```ts
type Omit<T, K> = { [KY in keyof T as KY extends K ? never : KY]: T[KY] };
```

Defined in: [@types/omit.ts:22](https://github.com/alpheusday/ts-vista/blob/1ba6146e29fd83f33e419a92e4cb6edea17b3886/package/src/@types/omit.ts#L22)

Construct a type with the properties of T except for those in type K.

### Example

```ts
import type { Omit } from "ts-vista";

type T = {
    a: string;
    b: number;
    c: boolean;
};

// D1 = { b: number; c: boolean; }
type D1 = Omit<T, "a">;

// D2 = { c: boolean; }
type D2 = Omit<T, "a" | "b">;
```

## Type Parameters

### T

`T`

### K

`K` _extends_ keyof `T`
