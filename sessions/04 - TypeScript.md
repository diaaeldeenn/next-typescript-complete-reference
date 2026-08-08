# TypeScript Session

---

## What is TypeScript?

TypeScript is a programming language built on top of JavaScript. It adds a type system to JavaScript, which means you can define exactly what kind of data a variable, function parameter, or return value should hold, and TypeScript will catch mistakes before your code even runs.

**TS is a Subset of JS** means that every valid JavaScript file is also valid TypeScript. TypeScript does not replace JavaScript, it extends it. You are writing JavaScript plus an extra layer of type information on top.

```
TS = JS + Types
```

TypeScript compiles (transpiles) down to plain JavaScript before it runs in the browser. The browser never sees TypeScript, it only sees the JavaScript that TypeScript produces.

| JavaScript | TypeScript |
| --- | --- |
| Loosely Typed | Strongly Typed |
| Types discovered at runtime | Type errors caught at compile time |
| `let x = "Diaa"` then `x = 24` is allowed | `let x = "Diaa"` then `x = 24` throws an error |

---

## How to Install TypeScript

```bash
npm i typescript -g
```

### How to Run a TypeScript File

```bash
tsc ./index.ts
```

This compiles `index.ts` into `index.js`. You then run the JavaScript file normally.

### tsconfig.json

For real projects, you create a config file instead of running `tsc` manually every time.

```bash
tsc --init
```

This generates a `tsconfig.json` file where you configure the compiler options for your project.

---

## Type Inference

If you do not specify a type, TypeScript automatically detects it from the value you assign. This is called **Type Inference**.

```tsx
let userName = "Diaa";     // TypeScript infers: string
let userAge = 24;           // TypeScript infers: number
let isMarried = false;      // TypeScript infers: boolean
```

After inference, TypeScript enforces that type. So trying to reassign a different type throws an error.

```tsx
let userName = "Diaa";
userName = 24; // Error: Type 'number' is not assignable to type 'string'
```

---

## Type Annotation

Type Annotation means you explicitly tell TypeScript what type a variable should hold.

```tsx
let userAge: number;
let userName: string;
let isMarried: boolean;
```

**Important:** Type names must always be lowercase.

```tsx
let age: Number; // Wrong
let age: number; // Correct

let name: String; // Wrong
let name: string; // Correct
```

---

## Type Assertion

Type Assertion means you are telling TypeScript “trust me, I know what type this will be.” You are not changing the actual value, you are just giving TypeScript a hint about what type to treat it as.

Use it when TypeScript cannot figure out the type itself, like when data comes from an API or a DOM element.

```tsx
// Without type assertion, TypeScript does not know the type of this data
let productArray = [
  { name: "iPhone", price: 18000 }
] as unknown as Product[];

// Another common example: getting a DOM element
const input = document.getElementById("myInput") as HTMLInputElement;
input.value = "Diaa"; // TypeScript now knows this is an input element
```

The `as unknown as Type` pattern is used when TypeScript refuses a direct assertion. It is a way to bypass TypeScript’s safety check when you are absolutely sure about the type.

---

## Basic Types

```tsx
let userAge: number = 24;
let userName: string = "Diaa";
let isMarried: boolean = false;
let nothing: null = null;
let notAssigned: undefined = undefined;
```

---

## Object Types

```tsx
let user: object = {}; // allows arrays and objects
let user: {} = {};     // allows everything except null and undefined
```

Both of these are too loose and not recommended. The proper ways are `interface` and `type`.

---

## interface

An `interface` describes the shape of an object. It tells TypeScript exactly what properties an object must have and what types those properties should be.

- First letter must be capital
- Convention: add `I` at the end of the name

```tsx
interface UserI {
  name: string;
  age: number;
  email: string;
}

let user: UserI = {
  name: "Diaa",
  age: 24,
  email: "diaaelseady@gmail.com",
};
```

### Optional Properties

Add `?` to make a property optional.

```tsx
interface UserI {
  name: string;
  age: number;
  phone?: string; // optional - can be missing
}

let user: UserI = {
  name: "Diaa",
  age: 24,
  // phone is missing but that's fine
};
```

### readonly Properties

Add `readonly` to prevent a property from being changed after it is set.

```tsx
interface UserI {
  readonly id: string;
  name: string;
}

let user: UserI = { id: "abc123", name: "Diaa" };
user.name = "sh";    // allowed
user.id = "xyz";     // Error: Cannot assign to 'id' because it is a read-only property
```

### Interface Inheritance (extends)

`interface` supports inheritance using `extends`.

```tsx
interface HumanI {
  name: string;
  age: number;
}

interface UserI extends HumanI {
  isMarried: boolean;
  email: string;
}

let user: UserI = {
  name: "Diaa",
  age: 24,
  isMarried: false,
  email: "diaaelseady@gmail.com",
};
```

`UserI` now has all the properties of `HumanI` plus its own.

---

## type

`type` is another way to define a custom type. It can describe objects, but also unions, tuples, and more complex types that `interface` cannot handle.

- First letter must be capital

```tsx
type UserT = {
  name: string;
  age: number;
};

let user: UserT = {
  name: "Diaa",
  age: 24,
};
```

### Combining Types with Intersection (&)

`type` does not support `extends`, but you can combine types using `&` (intersection).

```tsx
type HumanT = {
  name: string;
  age: number;
};

type UserT = {
  isMarried: boolean;
};

let user: HumanT & UserT = {
  name: "Diaa",
  age: 24,
  isMarried: false,
};
```

### interface vs type

|  | interface | type |
| --- | --- | --- |
| Inheritance | `extends` | `&` intersection |
| Can describe | Objects only | Objects, unions, tuples, primitives |
| Recommended for | Describing object shapes | Complex type combinations |

`interface` is the more commonly used and recommended option for describing object shapes because `extends` is cleaner to read than `&`, and most TypeScript codebases use it as the standard.

---

## Functions

You must define the type of every parameter, and you should define what the function returns.

```tsx
function add(x: number, y: number): number {
  return x + y;
}
```

### Optional Parameters

Add `?` to make a parameter optional. Optional parameters must come after required ones.

```tsx
function greet(name: string, greeting?: string): string {
  return `${greeting ?? "Hello"},${name}`;
}

greet("Diaa");          // "Hello, Diaa"
greet("Diaa", "Hey");   // "Hey, Diaa"
```

### void Return Type

If the function does not return anything, use `void`.

```tsx
function logMessage(message: string): void {
  console.log(message);
  // no return statement
}
```

### Function Type as a Parameter (Callback)

```tsx
function fetchData(url: string, callback: (data: string) => void): void {
  // simulate fetching
  callback("fetched data");
}

fetchData("https://api.example.com", (data) => {
  console.log(data);
});
```

---

## Generic Functions

A Generic Function lets you write one function that works with multiple types while still being type-safe. Instead of specifying a concrete type, you use a placeholder `<T>` that gets filled in when the function is called.

```tsx
function printList<T>(list: T[]): T[] {
  return list;
}

printList<string>(["Diaa", "sh"]);     // returns string[]
printList<number>([1, 2, 3]);           // returns number[]
```

Without generics, you would need to write a separate function for each type, or use `any` and lose type safety.

```tsx
// More real example: a function that returns the first item of any array
function getFirst<T>(list: T[]): T {
  return list[0];
}

const firstName = getFirst<string>(["Diaa", "sh"]); // TypeScript knows this is a string
const firstNumber = getFirst<number>([10, 20, 30]);  // TypeScript knows this is a number
```

---

## any vs unknown

Both `any` and `unknown` mean “I do not know the type yet”, but they behave very differently.

### any

`any` completely skips TypeScript’s type checking. You can do anything with an `any` value and TypeScript will not complain. This defeats the purpose of TypeScript.

```tsx
let value: any = "Diaa";
value = 24;           // no error
value = true;         // no error
value.toUpperCase();  // no error (even if value is a number at runtime, TypeScript won't catch it)
```

### unknown

`unknown` is the safe version of `any`. You can assign anything to it, but you cannot use it until you narrow down its type first.

```tsx
let value: unknown = "Diaa";

value.toUpperCase(); // Error: Object is of type 'unknown'

// You must check the type before using it
if (typeof value === "string") {
  value.toUpperCase(); // Now TypeScript knows it's a string, this is allowed
}
```

### any vs unknown

|  | any | unknown |
| --- | --- | --- |
| Can assign anything to it | Yes | Yes |
| Can use it without checking | Yes (unsafe) | No (must check first) |
| Recommended | No, avoid it | Yes, use this when the type is truly unknown |

Use `unknown` over `any` whenever possible. `any` is an escape hatch that removes all type safety, while `unknown` forces you to handle the type properly before using it.

---

## Arrays

```tsx
let allFriends: [] = [];          // only accepts an empty array, nothing can be added
let allFriends: [string] = ["Diaa"]; // a tuple with exactly one string
let allFriends: string[] = [];    // best way - an array of strings, any length
```

### [string] vs string[]

`[string]` is a Tuple with exactly one string. The length is fixed.

`string[]` is an array of strings with no size limit.

```tsx
let tuple: [string] = ["Diaa"];       // exactly one string, fixed
let names: string[] = ["Diaa", "sh"]; // any number of strings
```

---

## Union Types

Union means a variable can hold one type OR another type. Use `|` to separate the options.

```tsx
let id: string | number = "abc123";
id = 456; // also valid

let friends: (string | number)[] = ["Diaa", 24, "sh", 22];
```

Real-world example:

```tsx
function formatId(id: string | number): string {
  if (typeof id === "string") {
    return id.toUpperCase();
  }
  return id.toString();
}
```

---

## Tuple

A Tuple is a fixed-size array where each position has a specific type.

```tsx
let user: [string, number, boolean] = ["Diaa", 24, false];

// Position 0 must be string, position 1 must be number, position 2 must be boolean
// The order and types are enforced
```

Common real-world use: the return value of `useState` in React is a Tuple.

```tsx
const [count, setCount]: [number, (value: number) => void] = useState(0);
```

---

## Enum

An `enum` defines a set of named constants. Useful when you have a fixed set of options.

```tsx
enum UserRole {
  Admin = "admin",
  User = "user",
  Guest = "guest",
}

let role: UserRole = UserRole.Admin;
console.log(role); // "admin"
```

```tsx
enum OrderStatus {
  Pending,    // 0
  Processing, // 1
  Shipped,    // 2
  Delivered,  // 3
}

let status: OrderStatus = OrderStatus.Shipped;
console.log(status); // 2
```

---

## TypeScript in React

All React hooks are generic, meaning you can pass a type parameter to them.

### useState

```tsx
const [userName, setUserName] = useState<string>("");
const [userAge, setUserAge] = useState<number>(0);
const [user, setUser] = useState<UserI | null>(null);
const [products, setProducts] = useState<ProductI[]>([]);

// Union type when the state can be multiple types
const [id, setId] = useState<string | number>(0);
```

### useRef

```tsx
// Referencing a DOM element
const inputRef = useRef<HTMLInputElement>(null);
const divRef = useRef<HTMLDivElement>(null);

// Storing a mutable value (not a DOM element)
const countRef = useRef<number>(0);
```

```tsx
function SearchBar() {
  const inputRef = useRef<HTMLInputElement>(null);

  function handleFocus() {
    inputRef.current?.focus();
  }

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Search..." />
      <button onClick={handleFocus}>Focus</button>
    </div>
  );
}
```

### useContext

```tsx
interface ThemeContextI {
  theme: string;
  setTheme: (theme: string) => void;
}

const themeContext = createContext<ThemeContextI | null>(null);

// Consuming
const context = useContext(themeContext);
if (!context) throw new Error("Must be used inside ThemeContextProvider");
const { theme, setTheme } = context;
```

### Component Props

```tsx
interface ButtonPropsI {
  label: string;
  onClick: () => void;
  disabled?: boolean;
  variant?: "primary" | "secondary" | "danger";
}

function Button({ label, onClick, disabled = false, variant = "primary" }: ButtonPropsI) {
  return (
    <button onClick={onClick} disabled={disabled} className={`btn btn-${variant}`}>
      {label}
    </button>
  );
}
```

### children Prop

```tsx
import { ReactNode } from "react";

interface CardPropsI {
  title: string;
  children: ReactNode;
}

function Card({ title, children }: CardPropsI) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div>{children}</div>
    </div>
  );
}
```

### Event Types

```tsx
function handleChange(e: React.ChangeEvent<HTMLInputElement>): void {
  console.log(e.target.value);
}

function handleSubmit(e: React.FormEvent<HTMLFormElement>): void {
  e.preventDefault();
}

function handleClick(e: React.MouseEvent<HTMLButtonElement>): void {
  console.log("Clicked");
}
```

```tsx
function LoginForm() {
  const [email, setEmail] = useState<string>("");

  function handleSubmit(e: React.FormEvent<HTMLFormElement>): void {
    e.preventDefault();
    console.log(email);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e: React.ChangeEvent<HTMLInputElement>) =>
          setEmail(e.target.value)
        }
        placeholder="diaaelseady@gmail.com"
      />
      <button type="submit">Login</button>
    </form>
  );
}
```

### Most Common React TypeScript Types

| Type | When to use |
| --- | --- |
| `ReactNode` | The `children` prop — anything React can render |
| `ReactElement` | A single JSX element specifically |
| `React.FC` | Typing a function component (less common now, direct typing is preferred) |
| `React.ChangeEvent<HTMLInputElement>` | Input change events |
| `React.FormEvent<HTMLFormElement>` | Form submit events |
| `React.MouseEvent<HTMLButtonElement>` | Button click events |
| `React.KeyboardEvent<HTMLInputElement>` | Keyboard events on inputs |
| `HTMLInputElement` | Reference to an input DOM element |
| `HTMLDivElement` | Reference to a div DOM element |
| `Dispatch<SetStateAction<T>>` | The setter function from useState |

---

### Typing API Responses

In real projects, you always define an interface for the data coming from the API, then use it to type the state and function returns.

```tsx
interface ProductI {
  _id: string;
  name: string;
  price: number;
  category: string;
  image: string;
  description?: string;
}

interface ApiResponseI<T> {
  data: T;
  message: string;
  status: number;
}
```

```tsx
import { useState, useEffect } from "react";

function ProductsList() {
  const [products, setProducts] = useState<ProductI[]>([]);
  const [isLoading, setIsLoading] = useState<boolean>(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    async function fetchProducts(): Promise<void> {
      try {
        const response = await fetch("https://my-pet-store-api.vercel.app/products");
        const data: ApiResponseI<ProductI[]> = await response.json();
        setProducts(data.data);
      } catch (err) {
        setError("Failed to load products");
      } finally {
        setIsLoading(false);
      }
    }

    fetchProducts();
  }, []);

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;

  return (
    <ul>
      {products.map((product: ProductI) => (
        <li key={product._id}>
          {product.name} - {product.price} EGP
        </li>
      ))}
    </ul>
  );
}
```

---

*End of TypeScript Session*