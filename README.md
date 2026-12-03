<p align="center">
  <a href="README.fa.md">نسخه فارسی</a>
</p>

# Writing Custom Rules in ESLint

## Table of Contents:

> In this article, we'll go from the basic concepts of AST to implementing and testing Custom Rules in ESLint using JavaScript and TypeScript. (By clicking on the desired section in the table of contents below, you can navigate directly to that section.)

- [How ESLint Works and Introduction to AST](#how-eslint-works-and-introduction-to-ast)
- [AST Structure and Inspecting Code with Online Tools](#ast-structure-and-inspecting-code-with-online-tools)
- [Creating the Initial Custom Rule Structure and Reviewing the Settings](#creating-the-initial-custom-rule-structure-and-reviewing-the-settings)
- [Writing the First Custom Rule](#writing-the-first-custom-rule)
- [Adding a Custom Rule to the ESLint Configuration and Testing It](#adding-a-custom-rule-to-the-eslint-configuration-and-testing-it)
- [Differences Between ESLint in JavaScript and TypeScript and Introducing typescript-eslint](#differences-between-eslint-in-javascript-and-typescript-and-introducing-typescript-eslint)
- [Using typescript-eslint to Parse Code and Writing the First Custom Rule for TypeScript](#using-typescript-eslint-to-parse-code-and-writing-the-first-custom-rule-for-typescript)
- [Writing Tests for a Custom Rule](#writing-tests-for-a-custom-rule)

## How ESLint Works and Introduction to AST

The ESLint tool first Parses JavaScript code and converts it into an AST (Abstract Syntax Tree) to run the defined rules on the code and find potential problems. In other words, it creates a tree-like structure of our code. Then, by traversing this tree, it finds the desired parts and applies the defined rules to them.

Many tools use a similar approach. For example, PostCSS also converts CSS code into an AST and then applies the desired changes to the code based on the Plugins it has. For example, Tailwind CSS also used to work with PostCSS through a Plugin.

In ESLint, packages that we usually use alongside it, such as eslint-plugin-react, include different Rules that ESLint executes. In fact, ESLint is responsible for Parsing the code, traversing the AST, and executing the Rules defined in these Plugins.

## AST Structure and Inspecting Code with Online Tools

To see exactly the result of converting JavaScript code into an AST by ESLint, you can use https://ast-explorer.dev or similar websites.

For example, in the image below, you can see the result of converting a `console.log()` into an AST using ESLint. In the following, we'll examine all the required parts of this AST:

![Example of AST structure](./assets/ASTExplorerLOG.png)

The important part for us is body and its contents. The first thing we see in body is an ExpressionStatement.

Statements refer to instructions that perform an action or operation, such as declaring a variable, defining a condition, or defining a Function.

However, an Expression is a part of the code that ultimately produces a value. For example, in this code:

```js
const result = 10 + 20;
```

Here, 10 + 20 is an Expression that produces the value 30.

Another example is the following code:

```js
const user = getUser();
```

In the example above, `getUser()` is an Expression that returns the result of executing the function.

The difference between these two is that an Expression produces a value and can be used inside another Expression, but a Statement is an independent instruction for performing an operation and is written as an independent part of the code.

We also have another case, like what we had in the image above, which is ExpressionStatement. This happens when we have an Expression, but it is written as an independent statement. For example, the same `console.log('Amir')` we had. In fact, it is a Statement that holds an Expression inside it.

We have different types of Statements, such as FunctionDeclaration, VariableDeclaration, and...

For example, in the example above, if we had defined a function independently instead of `console.log()`, we would see a FunctionDeclaration instead of an ExpressionStatement. Of course, this does not change anything in the explanation above, because FunctionDeclaration is also a type of Statement.

Example of converting function code into an AST:

![Example of AST structure](./assets/ASTExplorerFUNC.png)

Next, we reach the expression section of the AST, whose type is CallExpression:

```js
expression: CallExpression {
  type: "CallExpression",
  start: 0,
  end: 19,
  loc: { start, end }
  callee: MemberExpression { type, start, end, loc, object, ... +3 }
  arguments: [ 1 element ]
  optional: false,
}
```

Here, expression actually holds the Node related to our Expression, but the structure of this Node can have different forms. In the `console.log()` example we had, since we are calling a function, the Node held by expression is of type CallExpression.

However, we may have different cases in different code. For example, something like this:

```js
a ? b : c;
```

We have a Node of type ConditionalExpression.

The next parts that are important to us in the example of converting Log into an AST are the following two parts:

```js
callee: MemberExpression { type, start, end, loc, object }
arguments: [ 1 element ]
```

The callee section specifies which function is being called. In our example, its type is MemberExpression, because we are calling the log method from an Object named console:

```js
callee: MemberExpression {
  type: "MemberExpression",
  start: 0,
  end: 11,
  loc: { start, end }
  object: Identifier { type, start, end, loc, name }
  property: Identifier { type, start, end, loc, name }
  computed: false,
  optional: false,
}
```

However, if we had directly called a function named `getUser()` instead of `console.log()`, the type of the callee section would be Identifier.

Next, if we enter the Object section in the callee related to our `console.log()`, we reach a Node of type Identifier, where the important part for us is the name value inside it. This value indicates the name of the Object, meaning console, and when writing a Rule in ESLint, we can use this name to write our condition and specify exactly what our condition should be applied to:

```js
object: Identifier {
  type: "Identifier",
  start: 0,
  end: 7,
  loc: { start, end }
  name: "console",
}
```

Alongside Object, there is also a Property section, which in our example is of type Identifier. The important value for us here is the name inside Property, which is equal to log. This part is also useful when writing a Custom Rule, along with the other parts that have been explained so far:

```js
property: Identifier {
  type: "Identifier",
  start: 8,
  end: 11,
  loc: { start, end }
  name: "log",
}
```

The second part, meaning arguments, includes the arguments that were passed to the function. In our `log` example, we only have one item, which is the same String we passed:

```js
arguments: [
  0: Literal {
    type: "Literal",
    start: 12,
    end: 18,
    loc: { start, end }
    value: "Amir",
    raw: "'Amir'",
}
]
```

In the example above, because our Argument was a String, the Node related to it is of type Literal. However, we also have different cases with different types. For example, for the following code, the type of our argument is ObjectExpression:

```js
console.log({ name: "Amir" });
```

The items explained above were the different parts of an AST for a `console.log()`. Different JavaScript code may have different values, but the overall structure is the same, and by viewing the output in AST converters, you can easily understand the code structure.

Of course, this result (AST) is related to ESLint's default Parser, meaning Espree, which uses the ESTree structure, and different Parsers may produce different outputs.

In this section, only the important and necessary items for becoming familiar with AST and writing the desired Custom Rule in the following sections have been explained, and the goal is not to fully teach AST.

There is no need to learn all the different AST values and forms or memorize them. This level of familiarity is enough to help with writing a Rule, and for different cases, you can easily understand the structure using AI and tools such as AST Explorer and write your desired Rules based on it.

## Creating the Initial Custom Rule Structure and Reviewing the Settings

The following code is the initial structure for writing a Custom Rule, and in the following, we'll examine its different parts step by step:

```js
import type { Rule } from 'eslint'

const firstCustomRule: Rule.RuleModule = {
  meta: {
    type: '',
    docs: {
      description: '',
    },
    messages: {},
    schema: [],
  },
  create(context) {
    return {}
  },
}

export default firstCustomRule
```

The meta section includes information and settings related to the Rule. This section specifies what type of rule it is, what descriptions it has, and what Options it receives.

The first property is `type`, which accepts 3 values:

The `problem` value is for rules that identify code problems, such as using an undefined variable.

The `suggestion` value is for rules that provide suggestions to improve the code.

And the `layout` value is for rules that check the appearance of the code, such as spacing and line positioning.

The next option is docs, which includes the documentation information of the Rule. For example, the description property in the code above is used to describe what the Rule does.

The next part is messages, where we can define different messages in the form of `key: value` and then access them in different parts of the Rule using the `key`, without needing to write the message again:

```js
messages: {
  unexpectedConsole: 'Unexpected console.log usage.',
}
```

In this section, we define messages that the Rule can report when identifying a problem. For example, in the example above, using `unexpectedConsole`, which is our message `key`, we can access the desired message in different parts of the Rule and use it.

The next value is `schema`, which specifies what Options the Rule can receive through ESLint settings and what their structure should look like:

```js
schema: [
  {
    type: "object",
    properties: {
      suffix: {
        type: "string",
      },
    },
    additionalProperties: false,
  },
],
```

For example, in the example above, we have an Object that includes a Property named suffix, and this Property can receive a value of type string. Also, by using `additionalProperties`, we have restricted the ability to receive additional Properties.

The next section is `create(context)`, which is considered the most important part of a Custom Rule, because we implement the main logic of the Rule inside it.

The `context` value is an object that provides us with the information and tools needed to implement the Rule, such as access to file information and Rule settings, receiving the Options configured by the user, access to the Source Code, and reporting the identified problem in the code.

The `create` function must ultimately return an object whose keys are the names of different Nodes in the AST that we discussed in the previous section, and the value of each key is a function:

```js
create(context) {
  return {
    CallExpression(node) {
      // Check the Node
    }
  }
}
```

In the example above, ESLint executes the function related to the specified Node when it reaches that Node while traversing the AST. These functions are called Listeners. Therefore, by using Listeners, we can examine our desired Nodes in the AST and report a problem if one exists.

Also, in the meta section, besides the items above, there are other options that we can define, such as `languages: ["js/js"]`, which is used to specify the languages for which the Rule is designed, or `fixable: "code"`, which indicates that the Rule supports Auto-fix.

However, we are not going to examine all the settings one by one and explain their usage. In the following, we'll work with the same items we have explained, and whenever necessary, we'll add other options and learn about them.

Our goal is to write a Custom Rule and become familiar with the overall process, not to learn every single Option. If you need more information, you can refer to the ESLint documentation or get help from AI.

## Writing the First Custom Rule

In this section, we'll complete our Custom Rule and write the first rule. The responsibility of this Rule is to find all direct calls to `console.log()` and report an error for them. It also supports Auto-fix, meaning we can automatically remove these calls from the code using the `--fix` command.

The example code is as follows, and in the following, we'll examine its new parts:

```js
import type { Rule } from 'eslint'

const noConsoleLog: Rule.RuleModule = {
  meta: {
    type: 'problem',
    docs: {
      description: 'Disallow console.log()',
    },
    fixable: 'code',
    messages: {
      unexpected: 'Unexpected console.log() statement.',
    },
    schema: [],
  },

  create(context) {
    return {
      CallExpression(node) {
        if (
          node.callee.type === 'MemberExpression' &&
          node.callee.object.type === 'Identifier' &&
          node.callee.object.name === 'console' &&
          node.callee.property.type === 'Identifier' &&
          node.callee.property.name === 'log'
        ) {
          context.report({
            node,
            messageId: 'unexpected',
            fix(fixer) {
              if (node.parent.type !== "ExpressionStatement") {
               return null;
            }
              return fixer.remove(node.parent)
            },
          })
        }
      },
    }
  },
}

export default noConsoleLog
```

The new and main part of this code is the section added inside `CallExpression`.

In the AST, whenever a function or method is called, it is identified by the `CallExpression` type. Next, we also have the node parameter, which is related to the same part of the code that ESLint is currently examining.

For example, in the `console.log('Hello')` code, when ESLint reaches `CallExpression`, the value of `node` has a structure approximately similar to the following code:

```js
{
  type: 'CallExpression',
  callee: {
    type: 'MemberExpression',
    object: {
      type: 'Identifier',
      name: 'console'
    },
    property: {
      type: 'Identifier',
      name: 'log'
    }
  },
  arguments: [
    {
      type: 'Literal',
      value: 'Hello'
    }
  ]
}
```

The same structure that we became familiar with in the previous sections when examining the AST.

Next, using this same structure, we'll write our desired Rule. For example, in the following code snippet, by defining conditions based on the AST structure, we can find `console.log()` calls and configure the error message and Auto-fix for them:

```js
CallExpression(node) {
  if (
    node.callee.type === 'MemberExpression' &&
    node.callee.object.type === 'Identifier' &&
    node.callee.object.name === 'console' &&
    node.callee.property.type === 'Identifier' &&
    node.callee.property.name === 'log'
  ) {
    context.report({
      node,
      messageId: 'unexpected',
      fix(fixer) {
        if (node.parent.type !== "ExpressionStatement") {
          return null;
        }
        return fixer.remove(node.parent)
      },
    })
  }
},
```

In the example above, using `context.report`, we send a report if the condition is met. This report is an object that includes different options.

The `node` option specifies which Node in the AST has encountered an error and which part of the code the error should be reported on. The `messageId` option also specifies the message identifier that should be displayed when reporting the error.

Finally, `fix` is a function that defines the code correction operation. The `fixer` parameter is also an object that ESLint provides us with so that we can apply our desired changes to the code. In the example above, we first use a condition to check that the parent Node is of type `ExpressionStatement`, because only in this case can we remove the entire `console.log()` statement without causing a problem in the code structure. Otherwise, by returning null, we specify that Auto-fix should not be performed. Finally, using `fixer.remove(node.parent)`, we remove the specified Node from the code.

Also, in the meta section and inside the initial code, we added the `'fixable: 'code` option, which informs ESLint that this Custom Rule supports Auto-fix.

## Adding a Custom Rule to the ESLint Configuration and Testing It

In this section, using the customPlugin that we create in our ESLint configuration, we make the Custom Rule we wrote available to ESLint. The reason for this is that in its architecture, ESLint makes Rules available to the Config through Plugins, and we must use the same approach:

```js
import { defineConfig } from "eslint/config";
import noConsoleLog from "./no-console-log.js";

const customPlugin = {
  rules: {
    "no-console-log": noConsoleLog,
  },
};

export default defineConfig([
  {
    files: ["**/*.js"],

    plugins: {
      custom: customPlugin,
    },

    rules: {
      "custom/no-console-log": "error",
    },
  },
]);
```

By adding this section, now when we run the `eslint .` command, if `console.log()` exists in the code, the following error will be reported:

```js
error  Unexpected console.log() statement  custom/no-console-log

✖ 1 problem (1 error, 0 warnings)
  1 error and 0 warnings potentially fixable with the `--fix` option.
```

Also, running the `eslint . --fix` command removes all `console.log()` calls existing in the code.

In addition to these, in VS Code, if the ESLint extension is installed, a red underline should appear under all `console.log()` calls, just like other ESLint Rules.

## Differences Between ESLint in JavaScript and TypeScript and Introducing typescript-eslint

You may want to write Custom Rules for TypeScript as well, for example, a rule that requires using Type instead of Interface to define Arrays. However, we cannot do something like this with the current approach, because ESLint's default Parser (Espree) does not support TypeScript code and does not have the ability to convert structures such as `Interface` into an `AST`.

To solve this problem, we can use the [typescript-eslint](https://typescript-eslint.io/) package. This package has its own Parser that can Parse TypeScript code and build the AST related to it. It also provides us with tools and capabilities for writing Rules. In addition, it has its own Plugins for TypeScript that we can use to identify errors and improve our code.

## Using typescript-eslint to Parse Code and Writing the First Custom Rule for TypeScript

In the following code, using the [typescript-eslint](https://typescript-eslint.io/) package, we have written a Rule to enforce the use of Type Alias instead of Interface when defining arrays, which reports an error if Interface is used to extend Array or ReadonlyArray:

```ts
import { AST_NODE_TYPES, ESLintUtils } from "@typescript-eslint/utils";

type Options = [];

type MessageIds = "useType";

const requireTypeForArray = ESLintUtils.RuleCreator.withoutDocs<
  Options,
  MessageIds
>({
  name: "require-type-for-array",
  meta: {
    type: "problem",
    docs: {
      description: "Enforce type aliases for array type declarations",
    },
    messages: {
      useType:
        "'{{name}}' must be declared using a type alias instead of extending an array type.",
    },
    schema: [],
  },

  defaultOptions: [],

  create(context) {
    return {
      TSInterfaceDeclaration(node) {
        const extendsArray = node.extends.some((heritage) => {
          if (heritage.expression.type !== AST_NODE_TYPES.Identifier) {
            return false;
          }

          return ["Array", "ReadonlyArray"].includes(heritage.expression.name);
        });

        if (!extendsArray) {
          return;
        }

        context.report({
          node: node.id,
          messageId: "useType",
          data: {
            name: node.id.name,
          },
        });
      },
    };
  },
});

export default requireTypeForArray;
```

In the example above, we used [typescript-eslint](https://typescript-eslint.io/) to write a Rule that has a structure very similar to the previous Rules we wrote for JavaScript, and the way we use it will also be the same.

You can review the items used in the Rule above through the [typescript-eslint](https://typescript-eslint.io/) documentation. Explaining these items is outside the scope of this article.

## Writing Tests for a Custom Rule

To test the Custom Rule we wrote, we can use `RuleTester()` provided by the ESLint package.

The following example code is a test for the Custom Rule related to `console.log()` that we wrote in the previous examples. In the following, we'll examine the different parts of this code:

```js
import { RuleTester } from "eslint";
import noConsoleLog from "./no-console-log.js";

const ruleTester = new RuleTester();

ruleTester.run("no-console-log", noConsoleLog, {
  valid: [
    "console.warn('Warning')",
    "console.error('Error')",
    "const message = 'Hello World'",
  ],

  invalid: [
    {
      code: "console.log('Hello World')",
      output: "",
      errors: [
        {
          messageId: "unexpected",
        },
      ],
    },
  ],
});
```

We use the `run()` method provided by the RuleTester class to execute the test. The first value we pass to this method is the name of the desired Rule, the second value is the Rule itself, and the third value is an Object containing the test settings.

Our settings object includes the valid section, which represents an array of valid code examples that should not cause any errors. After that, we have the invalid section, which includes an array of invalid test cases. The code value specifies the code that we expect to cause an error, the output value specifies the expected output after Auto-fix is executed, and errors includes information about the expected errors. For example, messageId specifies the message identifier that we expect to be reported for this error.

We can also use tools such as Jest or Vitest to write tests.

### If you found this article helpful, I'd appreciate it if you could give this repository a star. ❤️