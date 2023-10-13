## Typescript course notes

What's typescript and why use it?
- Its javascript with type checking. We explicity set the type of our variables upon declaration. The typescript compiler will check if something is wrong and can catch mistakes when compiling. 
For example, when declaring a variable to a number, you cannot set it to a string.
> cleaner more precise code > good for large project by catching nasty bugs
> must always be complied to javascript
 

 Compile by command:
 `tsc index.ts` compiles your ts to es5 javascript which is an older specification / version. (And supported by more browsers)

 Types in typescript:
 - boolean
 - string
 - number
 - any
 - tuple: Fixed array length with specifics type for each array item. This is the most value with two values, like key value pair
 - Enums: represented a list of related constants. For example:
const enum Size { Small = 1, Medium, Large}
Note: By using const the compiled will generate a more optimized code

When a function is :void it means that its not returning a value. So TS compiler can infer the type of the return value.
You can specify the return type in a function by adding the type after the parameters, like this:
    ```
    function calculateTax(income: number): number {
        return 0;
    }
    ```
If u forget to return a value you'll get a compilation error immediately. So always annotate your functions!
- You can also make a parameter option by adding a question mark, like this (see taxYear):
    ```
    function calculateTax(income: number, taxYear?: number): number {
        return 0;
    }
    ```
- Instead of making it optional you can give a default value as well, likes this:
`function calculateTax(income: number, taxYear = 2022): number {`
- We can also add types to objects. If you make them `readonly` you'll prevent modifying the value of this property.

- JavaScript methods are actions that can be performed on objects. For example:
```
    const person = {
    firstName: "John",
    lastName: "Doe",
    id: 5566,
    fullName: function() {
        return this.firstName + " " + this.lastName;
    }
    };
```

- By an using type alias we can define custom types. In a type alias you can define all the properties and methods an object can have and reuse it for other objects later.
```
type Employee = {
    readonly id: number,
    name: string,
    retire: (date: Date) => void
}

let employee: Employee = {
    id: 1,
    name: 'Mosh',
    retire: (date: Date) => {
        console.log(date);
    }
}

```

- With Union types you can give a variable, function or parameter more than 1 type. In this case you use a vertical bar / pipeline:
`function kgToLbs(weight: number | string) {}`
- If a parameter can have two types, you actually want to "Narrow" (typechecking) it and check the type. Based on the type, you can execute some code.
if(typeof weight === 'number') {
    return weight * 2.2 
} else { return parseInt(weight) * 2.2}
- With intersection you can combine types by using the &.
- Sometimes you the limit the values you can assign to a variable. Therefore we use literal types. For example, we can limit a number by annotating the specific value which can be 50 OR 100:
`let quantity: 50 | 100 = 50`
- Trick: the optional property access operator. Adding a question mark again to only execute someting that is not null or undefined. Like this: console.log(customer?.birthday)
We can do this with arrays as well. This is called the optional element access operator: `customers?[0]`
You can do this for calling a function as well. For example if the log() function is not an actual function. `log?('a')` > this says only execute if the function is an actual function.