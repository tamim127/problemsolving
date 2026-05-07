# Understanding TypeScript Generics: Building Reusable, Type-Safe Code

## Introduction

আমরা যখন code লিখি, অনেক সময় একই ধরনের কাজ বারবার করতে হয় — শুধু data type আলাদা হয়। যেমন একটা function যেটা number array-এর first element return করে, আবার আরেকটা function string array-এর first element return করে। এখানে কাজ একই, শুধু type ভিন্ন। **Generics** এই সমস্যার সমাধান — একবার code লিখো, যেকোনো type-এ কাজ করবে।

---

## Generics ছাড়া সমস্যা কী?

ধরি আমরা একটা function বানাতে চাই যেটা array-এর প্রথম element return করবে:

```typescript
function getFirstNumber(arr: number[]): number {
  return arr[0];
}

function getFirstString(arr: string[]): string {
  return arr[0];
}
```

দুইটা function-ই একই কাজ করছে — শুধু type আলাদা। এটা code duplication। আমরা `any` ব্যবহার করতে পারি, কিন্তু তাহলে type safety হারিয়ে যাবে।

```typescript
function getFirst(arr: any[]): any {
  return arr[0]; // return type কী? কিছু জানা যাচ্ছে না
}
```

---

## Generics দিয়ে সমাধান

Generics ব্যবহার করলে আমরা একটাই function লিখতে পারি যেটা যেকোনো type-এ কাজ করবে — এবং type safety-ও থাকবে:

```typescript
function getFirst<T>(arr: T[]): T {
  return arr[0];
}

const num = getFirst<number>([1, 2, 3]); // num এর type: number
const str = getFirst<string>(["a", "b", "c"]); // str এর type: string
```

এখানে `<T>` হলো একটা **type parameter**। Function call করার সময় আমরা বলে দিচ্ছি `T` কী হবে। TypeScript তখন পুরো function-এ সেই type enforce করে।

---

## Generic Constraints

কখনো কখনো আমরা চাই যে generic type-এ কিছু নির্দিষ্ট property থাকুক। এজন্য `extends` keyword ব্যবহার করি:

```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: "Alice", age: 25 };

const name = getProperty(user, "name"); // "Alice"
const age = getProperty(user, "age"); // 25

// getProperty(user, "email"); // Error! "email" নেই user-এ
```

এখানে `K extends keyof T` মানে হলো — `K` অবশ্যই `T` object-এর কোনো key হতে হবে। ভুল key দিলে TypeScript error দিবে।

---

## Generic Interface

Interface-এও Generics ব্যবহার করা যায়:

```typescript
interface ApiResponse<T> {
  status: number;
  data: T;
  message: string;
}

const userResponse: ApiResponse<{ name: string; age: number }> = {
  status: 200,
  data: { name: "Alice", age: 25 },
  message: "Success",
};

const productResponse: ApiResponse<{ title: string; price: number }> = {
  status: 200,
  data: { title: "Phone", price: 500 },
  message: "Success",
};
```

একটাই `ApiResponse` interface — কিন্তু `data`-র type আলাদা আলাদা হতে পারে। এটাই Generics-এর power।

---

## Generic Class

Class-এও Generics কাজ করে:

```typescript
class Box<T> {
  content: T;

  constructor(content: T) {
    this.content = content;
  }

  getContent(): T {
    return this.content;
  }
}

const numberBox = new Box<number>(100);
const stringBox = new Box<string>("Hello");

numberBox.getContent(); // 100
stringBox.getContent(); // "Hello"
```

---

## Conclusion

Generics হলো TypeScript-এর একটা অত্যন্ত powerful feature। এটা আমাদের সাহায্য করে:

- **Code duplication কমাতে** — একবার লিখো, সব type-এ কাজ করবে
- **Type safety বজায় রাখতে** — `any`-এর মতো unsafe না
- **Reusable component বানাতে** — function, interface, class সবখানে কাজ করে

যেকোনো বড় TypeScript project-এ Generics ব্যবহার করা essential। এটা code কে clean, safe, এবং maintainable রাখে।
