# The Dangers of `any` and Why `unknown` is the Safer Alternative in TypeScript

## Introduction

TypeScript-এর সবচেয়ে বড় সুবিধা হলো **type safety**। এটা আমাদের code-এ bug ধরতে সাহায্য করে আগেই — মানে code run করার আগেই। কিন্তু TypeScript-এ দুইটা special type আছে — `any` আর `unknown` — যেগুলো unpredictable data handle করতে ব্যবহার হয়। এই blog-এ আমরা দেখবো কেন `any` কে "type safety hole" বলা হয়, কেন `unknown` safer, এবং **type narrowing** কী জিনিস।

---

## `any` কেন Dangerous?

`any` type ব্যবহার করলে TypeScript কোনো type checking করে না। মানে আপনি যেকোনো কিছু করতে পারবেন — কোনো error দেখাবে না।

```typescript
let data: any = "Hello";

data = 42;
data = true;
data.toUpperCase(); // Runtime error! কারণ data এখন boolean
```

উপরের code-এ TypeScript কোনো error দেখাবে না। কিন্তু code run করলে crash করবে। এটাই `any`-এর সমস্যা — এটা TypeScript-এর type system কে পুরোপুরি বন্ধ করে দেয়।

### `any`-এর সমস্যা সংক্ষেপে:

- কোনো type checking হয় না
- যেকোনো property access করা যায় — ভুল হলেও error দেখায় না
- Bug ধরা যায় না compile time-এ

---

## `unknown` কেন Safer?

`unknown` type-ও যেকোনো value রাখতে পারে — ঠিক `any`-এর মতো। কিন্তু পার্থক্য হলো — `unknown` ব্যবহার করার আগে **type check করতে হয়**।

```typescript
let data: unknown = "Hello";

// এটা error দিবে:
// data.toUpperCase();

// আগে type check করতে হবে:
if (typeof data === "string") {
  data.toUpperCase(); // এখন কোনো সমস্যা নেই
}
```

এভাবে `unknown` আমাদের বাধ্য করে type check করতে, ফলে code অনেক safe হয়।

### `any` vs `unknown` তুলনা:

| Feature           | `any`                  | `unknown`                |
| ----------------- | ---------------------- | ------------------------ |
| যেকোনো value রাখা | হ্যাঁ                  | হ্যাঁ                    |
| Direct ব্যবহার    | হ্যাঁ (unsafe)         | না (আগে check করতে হবে) |
| Type Safety        | নেই                    | আছে                     |
| কখন ব্যবহার করবো  | এড়িয়ে চলা উচিত       | Unpredictable data-র জন্য |

---

## Type Narrowing কী?

Type narrowing হলো এমন একটা technique যেখানে আমরা code-এর মধ্যে check করে TypeScript কে বলে দিই যে একটা variable আসলে কোন type-এর।

### `typeof` দিয়ে Type Narrowing:

```typescript
function printValue(value: string | number): string {
  if (typeof value === "string") {
    return value.toUpperCase();
  } else {
    return value.toFixed(2);
  }
}
```

এখানে `typeof` check করার পরে TypeScript জানে যে `if` block-এর ভিতরে `value` হলো `string`, আর `else` block-এ `number`।

### `instanceof` দিয়ে Type Narrowing:

```typescript
class Dog {
  bark(): string {
    return "Woof!";
  }
}

class Cat {
  meow(): string {
    return "Meow!";
  }
}

function makeSound(animal: Dog | Cat): string {
  if (animal instanceof Dog) {
    return animal.bark();
  } else {
    return animal.meow();
  }
}
```

এখানে `instanceof` দিয়ে check করছি যে `animal` কোন class-এর instance।

---

## Conclusion

TypeScript ব্যবহার করলে `any` এড়িয়ে চলা উচিত কারণ এটা type safety নষ্ট করে দেয়। এর বদলে `unknown` ব্যবহার করা ভালো — কারণ এটা আমাদের বাধ্য করে type check করতে। আর type narrowing (`typeof`, `instanceof`) ব্যবহার করে আমরা safely যেকোনো unpredictable data handle করতে পারি। এটাই TypeScript-এর আসল শক্তি।
