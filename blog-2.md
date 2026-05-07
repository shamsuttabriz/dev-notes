Q.3: How do Generics allow you to build reusable components and functions that stay strictly typed regardless of the data structures passed in?

TypeScript এ Dynamic ভাবে Type set করার জন্য Generics ব্যাবহার করা হয়। যার মাধ্যমে clean এবং নির্ভুলভাবে dynamic ভাবে একাধিক টাইপ সেট করে কাজ করা যায়।

উদাহরণঃ

```ts
function getValue(value: string): string {
 return value;
}

// এটা শুধু string এর জন্য কাজ করে।
```

Generics ব্যবহার করলে:

```ts
function getValue<T>(value: T): T {
 return value;
}

// <T> = generic type
getValue<string>("Hello");
getValue<number>(123);
getValue<boolean>(true);

// সব গুলোর জন্য আলাদাভাবে টাইপ সেট না করে generic এর মাধ্যমে dynamic type set করেছি।
```
