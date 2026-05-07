# How the Four Pillars of OOP Help Manage Logic and Reduce Complexity in TypeScript

## Introduction

When a TypeScript project gets big, the code can become really messy and hard to manage. That is where Object Oriented Programming (OOP) comes in. OOP has four main pillars — Inheritance, Polymorphism, Abstraction, and Encapsulation. These help us write code that is organized, reusable, and easy to maintain. In this blog, I will explain each pillar with TypeScript examples.

## 1. Inheritance

Inheritance means one class can take properties and methods from another class. So we do not have to write the same code again and again.

```typescript
class Parent {
  name: string;
  age: number;
  address: string;

  constructor(name: string, age: number, address: string) {
    this.name = name;
    this.age = age;
    this.address = address;
  }

  getSleep(sleepTime: number) {
    return `${this.name} ${sleepTime} hours ghumai`;
  }
}

class Teacher extends Parent {
  designation: string;

  constructor(name: string, age: number, address: string, designation: string) {
    super(name, age, address);
    this.designation = designation;
  }

  takeClass(numberOfClass: number) {
    return `${this.name} takes ${numberOfClass} classes`;
  }
}

const teacher1 = new Teacher('Mr. Smart', 35, 'Bangladesh', 'Senior teacher');
```

Here the `Teacher` class got `name`, `age`, `address` and `getSleep()` from the `Parent` class using `extends`. We called `super()` to run the parent constructor. We only had to add the new stuff — `designation` and `takeClass()`.

## 2. Polymorphism

Polymorphism means the same method can behave differently in different classes. A child class can override the parent class method and give its own version.

```typescript
class Person {
  getSleep() {
    return 'I am a normal person and I sleep 10 hours';
  }
}

class Student extends Person {
  getSleep() {
    return 'I am a Student. I sleep 8 hours';
  }
}

class NextLevelDeveloper extends Person {
  getSleep() {
    return 'I am a Next Level Developer. I sleep 7 hours';
  }
}

const getSleepingHours = (params: Person) => {
  return params.getSleep();
};

const person1 = new Person();
const person2 = new Student();
const person3 = new NextLevelDeveloper();

getSleepingHours(person1); // "I am a normal person and I sleep 10 hours"
getSleepingHours(person2); // "I am a Student. I sleep 8 hours"
getSleepingHours(person3); // "I am a Next Level Developer. I sleep 7 hours"
```

The `getSleepingHours()` function takes a `Person` type, but it also works with `Student` and `NextLevelDeveloper`. Each class runs its own version of `getSleep()`. One function is handling three different behaviors — that is polymorphism.

## 3. Abstraction

Abstraction means hiding the implementation details and just creating a blueprint of what needs to be done. In TypeScript, we can use abstract classes or interfaces for this.

```typescript
abstract class MediaPlayer {
  abstract play(): void;
  abstract pause(): void;
  abstract stop(): void;
}

class MezbaPlayer extends MediaPlayer {
  play(): void {
    // actual implementation here
  }
  pause(): void {
    // actual implementation here
  }
  stop(): void {
    // actual implementation here
  }
}
```

The `MediaPlayer` abstract class just says what methods must exist — `play()`, `pause()`, `stop()`. But how they work is up to `MezbaPlayer` to decide. If someone creates a new player class, they must implement all three methods or TypeScript will give an error. This really helps keep the structure consistent in big projects.

## 4. Encapsulation

Encapsulation means protecting data from outside access. In TypeScript, we use `private`, `public`, and `readonly` access modifiers to control who can access what.

```typescript
class BankAccount {
  public readonly userId: number;
  public userName: string;
  private _userBalance: number;

  constructor(userId: number, userName: string, userBalance: number) {
    this.userId = userId;
    this.userName = userName;
    this._userBalance = userBalance;
  }

  private addBalance(balance: number) {
    this._userBalance = this._userBalance + balance;
  }

  callHiddenMethod(balance: number) {
    this.addBalance(balance);
  }
}

const mezbaBhaiAccount = new BankAccount(111, 'Mezba', 20);

// mezbaBhaiAccount._userBalance  — cannot access, it is private
// mezbaBhaiAccount.addBalance(100) — cannot access, it is private
mezbaBhaiAccount.callHiddenMethod(100); // this works
```

Here `_userBalance` is private — nobody can see or change the balance directly from outside. The `addBalance()` method is also private. Only `callHiddenMethod()` is public, which gives a controlled way to add balance. This is how we protect sensitive data.

## Conclusion

These four pillars work differently but together they make big projects much easier to handle. Inheritance lets us reuse code, Polymorphism gives us flexibility, Abstraction forces a clean structure, and Encapsulation keeps data safe. After practicing these in my course, I feel like managing a large TypeScript project without OOP would be really hard.
