<p align="center">
  <a href="README.md">English Version</a>
</p>

# آموزش نوشتن Custom Rule در ESLint

## فهرست مطالب:

> در این مقاله، از مفاهیم پایه AST تا پیاده‌ سازی و تست Custom Rule ها در ESLint با JavaScript و TypeScript پیش میریم. (با کلیک روی بخش مورد نظر در فهرست زیر میتونید مستقیما به اون بخش برید)

- [نحوه عملکرد ESLint و آشنایی با AST](#نحوه-عملکرد-eslint-و-آشنایی-با-ast)
- [ساختار AST و بررسی کد با ابزار های آنلاین](#ساختار-ast-و-بررسی-کد-با-ابزار-های-آنلاین)
- [ایجاد ساختار اولیه Custom Rule و بررسی تنظیمات](#ایجاد-ساختار-اولیه-custom-rule-و-بررسی-تنظیمات)
- [نوشتن اولین Custom Rule](#نوشتن-اولین-custom-rule)
- [اضافه کردن Custom Rule به کانفیگ ESLint و تست آن](#اضافه-کردن-custom-rule-به-کانفیگ-eslint-و-تست-آن)
- [تفاوت ESLint در JavaScript و TypeScript و معرفی typescript-eslint](#تفاوت-eslint-در-javascript-و-typescript-و-معرفی-typescript-eslint)
- [استفاده از typescript-eslint برای Parse کردن کد و نوشتن اولین Custom Rule مخصوص TypeScript](#استفاده-از-typescript-eslint-برای-parse-کردن-کد-و-نوشتن-اولین-custom-rule-مخصوص-typescript)
- [نوشتن تست برای Custom Rule](#نوشتن-تست-برای-custom-rule)

## نحوه عملکرد ESLint و آشنایی با AST

ابزار ESLint برای اجرای قوانین تعریف شده روی کد و پیدا کردن مشکلات احتمالی، ابتدا کد JavaScript رو Parse میکنه و به یک AST (Abstract Syntax Tree) تبدیل میکنه، یعنی ساختاری درختی از کد ما ایجاد میکنه. سپس با پیمایش این درخت، بخش های مورد نظر رو پیدا میکنه و قوانین تعریف شده رو روی اونها اعمال میکنه.

بسیاری از ابزار ها از رویکرد مشابهی استفاده میکنن، برای مثال PostCSS هم کد CSS رو به یک AST تبدیل میکنه و بعد بر اساس Plugin هایی که داره، تغییرات مورد نظر رو روی کد اعمال میکنه. برای مثال، Tailwind CSS هم از طریق یک Plugin با PostCSS کار میکرد.

در ESLint هم پکیج هایی که معمولا در کنار اون استفاده میکنیم، مثل eslint-plugin-react، شامل Rule های مختلفی هستن که ESLint اون ها رو اجرا میکنه. در واقع، ESLint وظیفه Parse کردن کد، پیمایش AST و اجرای Rule های تعریف شده در این Plugin ها رو بر عهده داره.

## ساختار AST و بررسی کد با ابزار های آنلاین

برای اینکه دقیقا نتیجه تبدیل کد JavaScript به AST توسط ESLint رو ببینید میتونید از سایت https://ast-explorer.dev یا موارد مشابه استفاده کنید.

مثلا در تصویر زیر نتیجه تبدیل یک `()console.log` به AST به وسیله ESLint رو میبینید که در ادامه تمام بخش های مورد نیاز این AST رو بررسی میکنیم:

![نمونه‌ای از ساختار AST](./assets/ASTExplorerLOG.png)

بخش مهم برای ما body و محتوای درون اون هست. اولین چیزی که در body میبینیم یک ExpressionStatement هست.

به دستوراتی که یک کار یا عملیات رو انجام میدن Statement گفته میشه، مثل تعریف یک متغیر، تعریف یک شرط یا تعریف یک Function.

اما Expression بخشی از کد هست که در نهایت یک مقدار تولید میکنه. مثلا در این کد:

```js
const result = 10 + 20;
```

در اینجا 10 + 20 یک Expression هست که مقدار 30 رو تولید میکنه.

یک مثال دیگه نمونه کد زیر هست:

```js
const user = getUser();
```

در مثال بالا `()getUser` یک Expression هست که نتیجه اجرای تابع رو برمیگردونه.

تفاوت این دو این هست که Expression یک مقدار تولید میکنه و میتونه داخل یک Expression دیگه استفاده بشه، اما Statement یک دستور مستقل برای انجام یک عملیات هست و به عنوان یک بخش مستقل از کد نوشته میشه.

یک حالت دیگه هم داریم، مثل چیزی که در تصویر بالا داشتیم که میشه ExpressionStatement. این زمانی اتفاق میوفته که یک Expression داشته باشیم اما به صورت یک دستور مستقل نوشته شده باشه. مثلا همون `console.log('Amir')` که داشتیم. در واقع یک Statement هست که یک Expression رو داخل خودش نگه میداره.

حالت های مختلفی از Statement داریم، مثل FunctionDeclaration، VariableDeclaration و...

مثلا در مثال بالا اگر به جای `()console.log` یک تابع رو به صورت مستقل تعریف کرده بودیم، به جای ExpressionStatement یک FunctionDeclaration مشاهده میکردیم. البته این موضوع تفاوتی در توضیح بالا ایجاد نمیکنه، چون FunctionDeclaration هم زیر مجموعه Statement ها هست.

مثال تبدیل کد function به AST:
![نمونه‌ای از ساختار AST](./assets/ASTExplorerFUNC.png)

در ادامه AST به بخش expression میرسیم که type اون CallExpression هست:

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

اینجا expression در واقع Node مربوط به Expression ما رو نگهداری میکنه، اما ساختار این Node میتونه حالت های مختلفی داشته باشه. در مثال `()console.log` که داشتیم، چون یک تابع رو فراخوانی میکنیم، Node ای که expression نگهداری میکنه از تایپ CallExpression هست.

اما ممکنه در کد های مختلف حالت های متفاوتی داشته باشیم. مثلا برای چیزی مثل این:

```js
a ? b : c;
```

ما یک Node از نوع ConditionalExpression داریم.

بخش های بعدی که در مثال تبدیل Log به AST برای ما اهمیت دارن، دو بخش زیر هستن:

```js
callee: MemberExpression { type, start, end, loc, object }
arguments: [ 1 element ]
```

بخش callee مشخص میکنه چه تابعی در حال فراخوانی هست. در مثال ما نوع اون MemberExpression هست، چون داریم متد log رو از Object ای به نام console فراخوانی میکنیم:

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

اما اگه به جای `()console.log` یک تابع به اسم `()getUser` رو مستقیما فراخوانی کرده بودیم، type بخش callee از نوع Identifier بود.

در ادامه اگر وارد بخش Object در callee مربوط به `()console.log` خودمون بشیم، به یک Node از نوع Identifier میرسیم که بخش مهم برای ما مقدار name داخل اون هست. این مقدار اسم Object یعنی console رو نشون میده و موقع نوشتن Rule در ESLint میتونیم با استفاده از این name شرط خودمون رو بنویسیم و مشخص کنیم که دقیقا شرط ما روی چه چیزی باید اعمال بشه:

```js
object: Identifier {
type: "Identifier",
start: 0,
end: 7,
loc: { start, end }
name: "console",
}
```

در کنار Object یک بخش Property هم هست که در مثال ما از نوع Identifier هست. مقدار مهم برای ما اینجا مقدار name داخل Property هست که برابر log هست و این قسمت هم در کنار بخش های دیگه که تا الان توضیح داده شده، موقع نوشتن Custom Rule کاربردی هست:

```js
property: Identifier {
type: "Identifier",
start: 8,
end: 11,
loc: { start, end }
name: "log",
}
```

بخش دوم یعنی arguments شامل آرگومان هایی هست که به تابع ارسال شدن. در مثال `log` ما فقط یک مورد داریم، همون String ای که پاس دادیم:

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

در مثال بالا چون Argument ما یک String بود، در نتیجه Node مربوط به اون از نوع Literal هست. اما حالت های مختلفی هم داریم که type های متفاوتی دارن. مثلا برای کد زیر type آرگومان ما ObjectExpression هست:

```js
console.log({ name: "Amir" });
```

مواردی که در بالا توضیح داده شد اجزای مختلف یک AST برای یک `()console.log` بودن. کد های JavaScript مختلف ممکنه مقادیر متفاوتی داشته باشن، اما ساختار کلی به همین صورت هست و با مشاهده خروجی در مبدل های AST به راحتی میتونید ساختار کد رو درک کنید.

البته این نتیجه(AST) مربوط به Parser پیش فرض ESLint یعنی Espree هست که از ساختار ESTree استفاده میکنه و Parser های مختلف ممکنه خروجی های متفاوتی داشته باشن.

در این بخش فقط موارد مهم و ضروری برای آشنایی با AST و نوشتن Custom Rule مورد نظر در ادامه توضیح داده شد و هدف آموزش کامل AST نیست.

نیازی به یادگیری تمام مقادیر و حالت های مختلف AST یا حفظ کردن اونا نیست. صرفا همین آشنایی برای نوشتن Rule کمک میکنه و برای موارد مختلف هم با استفاده از AI و ابزار هایی مثل AST Explorer به راحتی میتونید ساختار رو درک کنید و Rule های مورد نظر خودتون رو بر اساس اون بنویسید.

## ایجاد ساختار اولیه Custom Rule و بررسی تنظیمات

کد زیر ساختار اولیه برای نوشتن یک Custom Rule هست که در ادامه بخش های مختلف اون رو مرحله به مرحله بررسی میکنیم:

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

بخش meta شامل اطلاعات و تنظیمات مربوط به Rule هست. این بخش مشخص میکنه Rule چه نوع قانونی هست، چه توضیحاتی داره و چه Option هایی دریافت میکنه.

اولین ویژگی `type` هست که 3 مقدار دریافت میکنه:

مقدار `problem` برای قوانینی هست که مشکلات کد رو شناسایی میکنن، مثل استفاده از متغیر تعریف نشده.

مقدار `suggestion` برای قوانینی هست که پیشنهاد هایی برای بهتر شدن کد ارائه میدن.

و مقدار `layout` برای قوانینی هست که ظاهر کد رو بررسی میکنن، مثل فاصله گذاری و نحوه قرار گیری خطوط.

گزینه بعدی docs هست که شامل اطلاعات مستنداتی Rule میشه. برای مثال، ویژگی description که در کد بالا قرار داره، برای توضیح کاری که Rule انجام میده استفاده میشه.

قسمت بعدی smessage هست که داخل اون میتونیم پیام های مختلف رو به صورت `key: value` تعریف کنیم و بعد با استفاده از `key` در قسمت های مختلف Rule به اونها دسترسی داشته باشیم، بدون اینکه نیاز به نوشتن دوباره پیام باشه:

```js
messages: {
  unexpectedConsole: 'Unexpected console.log usage.',
}
```

این قسمت پیام هایی رو تعریف میکنیم که Rule هنگام شناسایی یک مشکل میتونه گزارش کنه. مثلا در مثال بالا، با استفاده از `unexpectedConsole` که `key` پیام ما هست، میتونیم در قسمت های مختلف Rule به پیام مورد نظر دسترسی داشته باشیم و ازش استفاده کنیم.

مقدار بعدی `schema` هست که مشخص میکنه Rule چه Option هایی رو از طریق تنظیمات ESLint میتونه دریافت کنه و ساختار اونها باید به چه صورت باشه:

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

مثلا در مثال بالا، یک Object داریم که شامل یک Property به اسم suffix هست و این Property میتونه مقداری از نوع string دریافت کنه. همچنین با استفاده از `additionalProperties` امکان دریافت Property های اضافه رو محدود کردیم.

بخش بعدی `(context)create` هست که مهم ترین قسمت یک Custom Rule محسوب میشه، چون منطق اصلی Rule رو داخل اون پیاده سازی میکنیم.

مقدار `context` یک آبجکت هست که اطلاعات و ابزار های مورد نیاز برای پیاده سازی Rule رو در اختیارمون قرار میده، مثل دسترسی به اطلاعات فایل و تنظیمات Rule، دریافت Option هایی که کاربر تنظیم کرده، دسترسی به Source Code و گزارش مشکل شناسایی شده در کد.

تابع `create` در نهایت باید یک آبجکت برگردونه که کلید های اون نام Node های مختلف در AST هستن که در مبحث قبل درباره‌شون صحبت کردیم و مقدار هر کلید هم یک تابع هست:

```js
create(context) {
    return {
        CallExpression(node) {
            // بررسی Node
        }
    }
}
```

در مثال بالا، ESLint هنگام پیمایش AST، با رسیدن به Node های مشخص شده، تابع مربوط به اون Node رو اجرا میکنه. به این توابع اصطلاحا Listener گفته میشه. بنابراین با استفاده از Listener ها میتونیم Node های مورد نظر خودمون رو در AST بررسی کنیم و در صورت وجود مشکل، اون رو گزارش بدیم.

همچنین در بخش meta، بجز موارد بالا، گزینه های دیگه ای هم وجود دارن که میتونیم تعریف کنیم، مثل `languages: ["js/js"]` که برای مشخص کردن زبان هایی استفاده میشه که Rule برای اونها طراحی شده، یا `fixable: "code"` که نشون میده Rule قابلیت Auto-fix داره.

اما قرار نیست تمام تنظیمات رو یکی یکی بررسی کنیم و کاربردشون رو توضیح بدیم. در ادامه با همین مواردی که توضیح دادیم کار میکنیم و هر جا نیاز باشه، گزینه های دیگه رو هم اضافه میکنیم و درباره‌شون یاد میگیریم.

هدف ما نوشتن یک Custom Rule و آشنایی با کلیت کار هست، نه یادگیری تک تک تمام Option ها. اگر به موارد بیشتری نیاز داشتید، میتونید به داکیومنت ESLint مراجعه کنید یا از AI کمک بگیرید.

## نوشتن اولین Custom Rule

در این قسمت Custom Rule خودمون رو تکمیل میکنیم و اولین قانون رو مینویسیم. وظیفه این Rule پیدا کردن تمام فراخوانی های مستقیم `()console.log` و گزارش خطا برای اونهاست. همچنین قابلیت Auto-fix هم داره، یعنی با دستور fix-- میتونیم این فراخوانی ها رو به صورت خودکار از کد حذف کنیم.

نمونه کد به شرح زیر هست که در ادامه قسمت های جدید اون رو بررسی میکنیم:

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

بخش جدید و اصلی این کد، قسمت اضافه شده داخل `CallExpression` هست.

در AST هر بار که یک تابع یا متد فراخوانی بشه، با نوع `CallExpression` مشخص میشه. در ادامه هم پارامتر node رو داریم که مربوط به همون بخش از کد هست که ESLint در حال بررسی اون قرار داره.

برای مثال، در کد `console.log('Hello')` وقتی ESLint به `CallExpression` میرسه، مقدار `node` تقریبا ساختاری مشابه کد زیر داره:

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

همون ساختاری که در بخش های قبل و هنگام بررسی AST باهاش آشنا شدیم.

در ادامه با استفاده از همین ساختار، Rule مورد نظرمون رو مینویسیم. برای مثال، در قطعه کد زیر با تعریف شرط هایی بر اساس ساختار AST، میتونیم فراخوانی های `()console.log` رو پیدا کنیم و پیام خطا و Auto-fix رو برای اونها تنظیم کنیم:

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

در مثال بالا با استفاده از `context.report` و در صورت برقرار بودن شرط، یک گزارش ارسال میکنیم. این گزارش یک آبجکت شامل گزینه های مختلفی هست.

گزینه `node` مشخص میکنه کدوم Node از AST به خطا خورده و خطا باید روی کدوم قسمت گزارش بشه. گزینه `messageId` هم شناسه پیامی رو مشخص میکنه که هنگام گزارش خطا باید نمایش داده بشه.

در نهایت `fix` تابعی هست که عملیات اصلاح کد رو تعریف میکنه. پارامتر `fixer` هم آبجکتی هست که ESLint در اختیار ما قرار میده تا تغییرات مورد نظرمون رو روی کد اعمال کنیم. در مثال بالا ابتدا با استفاده از شرط بررسی میکنیم که Node والد از نوع `ExpressionStatement` باشه، چون فقط در این حالت میتونیم کل دستور `()console.log` رو بدون ایجاد مشکل در ساختار کد حذف کنیم. در غیر این صورت با برگردوندن null مشخص میکنیم که Auto-fix انجام نشه. در نهایت با استفاده از `fixer.remove(node.parent)` میاییم Node مشخص شده رو از کد حذف میکنیم.

همچنین در بخش meta و داخل کد اولیه، گزینه `'fixable: 'code` رو اضافه کردیم که وجود قابلیت Auto-fix در این Custom Rule رو به ESLint اعلام میکنه.

## اضافه کردن Custom Rule به کانفیگ ESLint و تست آن

در این بخش با استفاده از customPlugin که در کانفیگ ESLint خودمون ایجاد میکنیم، Custom Rule ای که نوشتیم رو در اختیار ESLint قرار میدیم. دلیل این کار این هست که ESLint در معماری خودش، Rule ها رو از طریق Plugin ها در اختیار Config قرار میده و ما هم باید از همین روش استفاده کنیم:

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

با اضافه کردن این قسمت، حالا با اجرای دستور `. eslint` در صورت وجود `()console.log` در کد، خطای زیر گزارش میشه:

```js
error  Unexpected console.log() statement  custom/no-console-log

✖ 1 problem (1 error, 0 warnings)
  1 error and 0 warnings potentially fixable with the `--fix` option.
```

همچنین اجرای دستور `eslint . --fix` تمام `()console.log` های موجود در کد رو حذف میکنه.

علاوه بر اینها، داخل VSC در صورت نصب بودن افزونه ESLint، باید زیر تمام `()console.log` ها خط قرمز نمایش داده بشه، مثل بقیه Rule های ESLint.

## تفاوت ESLint در JavaScript و TypeScript و معرفی typescript-eslint

ممکنه شما بخوایید برای TypeScript هم Custom Rule بنویسید، مثلا قانونی که استفاده از Type رو برای تعریف Array ها اجباری میکنه، اما با روش فعلی امکان انجام همچین کاری رو نداریم، چون Parser پیش فرض (Espree)ESLint از کد های TypeScript پشتیبانی نمیکنه و قابلیت تبدیل ساختار هایی مثل `Interface` به `AST` رو نداره.

برای حل این مشکل میتونیم از پکیج [typescript-eslint](https://typescript-eslint.io/) استفاده کنیم. این پکیج Parser مخصوص خودش رو داره که میتونه کد های TypeScript رو Parse کنه و AST مربوط به اونها رو بسازه. همچنین ابزار ها و قابلیت هایی برای نوشتن Rule در اختیار ما قرار میده. علاوه بر این ها، خودش هم Plugin هایی برای TypeScript داره که میتونیم از اونها برای خطایابی و بهبود کدمون استفاده کنیم.

## استفاده از typescript-eslint برای Parse کردن کد و نوشتن اولین Custom Rule مخصوص TypeScript

در کد زیر با استفاده از پکیج [typescript-eslint](https://typescript-eslint.io/) یک Rule برای اجباری کردن استفاده از Type Alias بجای Interface در تعریف آرایه ها نوشتیم که در صورت استفاده از Interface برای ارث بری از Array یا ReadonlyArray به ما خطا میده:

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

در مثال بالا از [typescript-eslint](https://typescript-eslint.io/) برای نوشتن Rule استفاده کردیم که ساختاری تا حد زیادی مشابه Rule های قبلی داره که برای JavaScript نوشتیم و نحوه استفاده از اون هم به همون شکل خواهد بود.

موارد استفاده شده در Rule بالا رو میتونید از طریق داکیومنت [typescript-eslint](https://typescript-eslint.io/) بررسی کنید. توضیح این موارد خارج از بحث این مقاله هست.

## نوشتن تست برای Custom Rule

برای تست کردن Custom Rule ای که نوشتیم، میتونیم از `()RuleTester` که پکیج ESLint در اختیار ما قرار میده استفاده کنیم.

نمونه کد زیر یک تست برای Custom Rule مربوط به `()console.log` هست که در مثال های قبلی نوشته بودیم. در ادامه بخش های مختلف این کد رو بررسی میکنیم:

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

از متد `()run` که کلاس RuleTester در اختیار ما قرار میده، برای اجرای تست استفاده میکنیم. مقدار اولی که به این متد میدیم، اسم Rule مورد نظر، مقدار دوم خود Rule و مقدار سوم یک Object شامل تنظیمات تست هست.

آبجکت تنظیمات ما شامل بخش valid هست که نشون دهنده آرایه ای از کد های معتبره که نباید باعث ایجاد خطا بشن. بعد از اون بخش invalid رو داریم که شامل آرایه ای از تست های نامعتبره. مقدار code کدی رو مشخص میکنه که انتظار داریم باعث ایجاد خطا بشه، مقدار output خروجی مورد نظر بعد از اجرا Auto-fix رو مشخص میکنه و errors هم شامل اطلاعات مربوط به خطاهای مورد انتظاره. برای مثال، messageId شناسه پیامی رو مشخص میکنه که انتظار داریم برای این خطا گزارش بشه.

همچنین میتونیم از ابزار هایی مثل Jest یا Vitest هم برای نوشتن تست ها استفاده کنیم.

### اگر این مقاله براتون مفید بود، خوشحال میشم با Star دادن به این Repository ازش حمایت کنید. ❤️
