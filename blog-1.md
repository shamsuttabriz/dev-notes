Q.1: Why is any labeled a "type safety hole," and why is unknown the safer choice for handling unpredictable data? Explain the concept of type narrowing. 








## কেন any কে “Type Safety Hole” বলা হয়?

any মানে হচ্ছে - এই variable এ যেকোনো কিছু থাকতে পারে, আর TypeScript কিছুই check করবে না, যেমন string, number, boolean etc, এক্ষেত্রে runtime  আমাদের অনেক ভুল আসতে পারে যেমনঃ

```ts
let data: any = "Hello";
data = 10;
data.toUpperCase(); //runtime error কিন্তু typescript কোন error দিবে না 
```

আরও যদি বলি -
TypeScript normally type check করে  কিন্তু any ব্যবহার করলে সেই safety completely bypass হয়
মানে type system-এ একটা গর্ত তৈরি হয় তাই একে বলা হয় Type Safety Hole বলে।

## কেন unknown safer?

unknown = আমি জানি না data কী আসতেছে , তাই আগে check করো যে ডাটা কি পরে ওইটা নিয়ে কাজ কর। যেমনঃ

```ts
let data: unknown = "Hello";

data.toUpperCase(); // এটা TypeScript allow করবে না এরর দিবে। আমরা এখন যেটা করতে পারি - 

if (typeof data === "string") {
 data.toUpperCase(); 
}
```

এটা হলে কোন এরর আসবে না। সেইফ থাকে। 

## Type Narrowing কী?

Type Narrowing মানে - একটা variable-এর actual type check করে সেটাকে specific type-এ convert করা

Example : typeof

```ts
function printLength(value: unknown) {
 if (typeof value === "string") {
   console.log(value.length); // string হিসেবে treat করছে
 }
}
```

Example : instanceof

```ts
if (value instanceof Date) {
 console.log(value.getFullYear());
}
```

Example : Custom Type Guard

```ts
function isString(val: unknown): val is string {
 return typeof val === "string";
}

if (isString(value)) {
 value.toUpperCase(); // safe
}
```
}
