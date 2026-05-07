# Why `any` is Type Safety Hole and Why `unknown` is the Safer Choice - Also, What is Type Narrowing?

## Introduction

When I first started learning TypeScript, I used `any` a lot because it just made all the errors it just made all the errors go away. But later I realized that using `any` basically dfeats the whole purpose of Type|Script. In this blog, I want to explain why `any` is risky, why `unknown` is better option, and how type narrowing works.

## Why is `any` Dangerous?

When you give a variable the `any` type, you are telling TypeScript to stop checking that variable. It will accept anything and let you do anything with it - no errors at all.

````typescript
let anything: any;

anything = 'Abdul Mazid';
anything = 42;
anything = true;

anything.toUpperCase(); // no error here, but it can crash at runtime
anything.foo.bar.baz; //TypeScript will allow this too! ```

The problem is - suppose you stored a number in `anything` and then called `.toUpperCase()` on it. TypeScript won't complain, but your code will crash when it runs. So basically, using `any` is the same as writing plain JavaScript. There is no type safety left.

## Whyt is `unknown` Safer?

`unknown` also accepts all types of values, just like `any`. But the big difference is — you cannot do anything with an `unknown` variable without checking its type first. TypeScript forces you to be safe.

```typescript
const discountCalculator = (input: unknown) => {
  if (typeof input === 'number') {
    const discountedPrice = input * 0.1;
    return discountedPrice;
  } else if (typeof input === 'string') {
    const [discountedPrice] = input.split(' ');
    return Number(discountedPrice) * 0.1;
  } else {
    return 'wrong Input';
  }
};
```

Here the `input` is `unknown`, so if you try to write `input * 0.1` directly, TypeScript will throw an error. You have to check `typeof input === 'number'` first. This way TypeScript makes sure you write safe code.

## What is Type Narrowing?

Type narrowing means reducing the possible types of a variable to a specific one. We use things like `typeof`, `in`, and `instanceof` to tell TypeScript what type a variable is inside a certain block.

### `typeof` Guard

```typescript
type StringOrNumber = string | number;

const checkType = (value: StringOrNumber): string => {
  if (typeof value === 'string') {
    return 'String';
  } else {
    return 'Number';
  }
};
```

After the `typeof value === 'string'` check, TypeScript knows that inside the if block, `value` is definitely a string. And in the else block, it is definitely a number.

### `in` Guard

```typescript
type NormalUserType = {
  name: string;
};

type AdminUserType = {
  name: string;
  role: 'Admin';
};

const getUserInfo = (user: NormalUserType | AdminUserType) => {
  if ('role' in user) {
    return `This ${user.name} and his role is : ${user.role}`;
  } else {
    return `This is  ${user.name}`;
  }
};
```

By checking `'role' in user`, TypeScript understands that user is an AdminUserType inside that block.

### `instanceof` Guard

```typescript
class Person {
  name: string;
  constructor(name: string) {
    this.name = name;
  }
}

class StudentFromParent extends Person {
  doStudy(studyTime: number) {
    return `${this.name} is studying for ${studyTime} hours`;
  }
}

const getUserInformation = (user: Person) => {
  if (user instanceof StudentFromParent) {
    user.doStudy(10);
  }
};
```

After the `instanceof` check, TypeScript knows that `user` is actually a `StudentFromParent`, so it allows access to the `doStudy()` method.

## Conclusion

In short — `any` is a shortcut that kills type safety. `unknown` is the safe version that forces you to check types before doing anything. And type narrowing is the technique we use to extract specific types from `unknown` or union types. So in real projects, always try to use `unknown` instead of `any`.
````
