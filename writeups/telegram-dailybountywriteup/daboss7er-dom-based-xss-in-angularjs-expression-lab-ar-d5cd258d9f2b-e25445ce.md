# DOM-Based XSS in AngularJS Expression LAB AR

- **Source URL:** https://medium.com/@daboss7er/dom-based-xss-in-angularjs-expression-lab-ar-d5cd258d9f2b
- **Fetched from:** https://medium.com/feed/@daboss7er
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15041 (id 15041)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*بسم الله الرحمن الرحيم*

**شرح عملي للاب PortSwigger، بدايةً من فهم AngularJS Expressions وصولًا إلى Function Constructor.**

### المقدمة

في المقالة دي هنتناول أحد أنواع DOM-Based XSS الموجودة في مكتبة AngularJS، وهنحل لاب من منصة PortSwigger Web Security Academy.

بدل ما نكتفي باستخدام الـ Payload وحفظه، هنحاول نفهم الفكرة اللي وراه، وإزاي AngularJS بتتعامل مع الـ Expressions، وإيه علاقة الـ Function Constructor بتنفيذ JavaScript.

هنبدأ بفهم المفاهيم الأساسية، وبعد كده هنربطها ببعض لحد ما نوصل لفهم الـ Payload المستخدم في اللاب.

### أولًا: فكرة الثغرة

الثغرة هنا في مكتبة JavaScript اسمها **AngularJS**، تم تطويرها بواسطة Google.

ملحوظة: انتهى الدعم الرسمي لـ AngularJS بنهاية عام 2021، وأعلنت Google عن ذلك في يناير 2022، وبالتالي لم تعد تحصل على تحديثات أو دعم رسمي.

اللاب ده موجود في خاصية البحث، وهنلاحظ إن الموقع بيستخدم AngularJS، والـ Search Input بيتم عرضه داخل منطقة AngularJS بتتعامل معاها.

اللاب ده هنكتب الـ Payload الأول، وبناءً عليه هنفهمه:

`{{$on.constructor('alert(1)')()}}`
لكن قبل ما نفهم الـ Payload، خلينا نجرب نعمل كود باستخدام المكتبة الأول.

### ثانيًا: تجهيز AngularJS

هنستدعي المكتبة دي عن طريق إضافة الكود ده في الـ head:

\<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js">\</script>

وعشان نعرف الـ HTML إننا هنستخدم مكتبة AngularJS هنكتب في الـ Tag بتاع الـ Body:

\<body ng-app>

الـ ng-app هنا عبارة عن Directive بتحدد المنطقة اللي AngularJS هتشتغل جواها.

وبالتالي AngularJS هتقدر تتعرف على الـ Expressions المكتوبة بالشكل ده:

`{{1 + 1}}`
والنتيجة هتكون:

2

طيب كده عرفنا إزاي نجهز الصفحة عشان نستخدم مكتبة AngularJS.

دلوقتي قبل ما نفهم الـ Payload، محتاجين نفهم حاجتين: إزاي نخلي الـ Function تتنفذ مباشرة، وإيه هو الـ constructor اللي هنستخدمه بعد كده.

### ثالثًا: إزاي نخلي الـ Function تستدعي نفسها؟

في طريقة إننا نفتح قوس في بداية الـ Function وبعد كده نقفله في آخر الـ Function، وبعد كده نضيف قوسين في الآخر بالشكل ده:

`(function test() {`    `return console.log("Test");`
})();

الطريقة دي اسمها **Immediately Invoked Function Expression (IIFE)**.

وبكده الـ Function هتتنفذ تلقائيًا بمجرد تقييم الـ Expression.

### رابعًا: ما هو الـ constructor؟

هي Property بتشير إلى الـ Function المسؤولة عن إنشاء الـ Object من نوع معين.

مثال على هذا:

let arr = \[1, 2, 3, 4, 5\];

هنا الـ arr عبارة عن Array.

console.log(arr.constructor);

هنا الـ Console هيعرض الـ Constructor الخاص بالـ Array.

طيب بما إن constructor بتشير للـ Function المسؤولة عن إنشاء النوع ده، إيه رأيك لو استخدمناها وأنشأنا بيها Array جديدة زي كده مثلًا:

console.log(arr.constructor(4, 5, 6));

النتيجة:

\[4, 5, 6\]

طيب دي فكرة حلوة، لو عندنا وصول لمتغير نوعه Function وعايزين نستخدم الـ Constructor الخاص بيه لإنشاء Function جديدة.

مثال:

```
let fun = function() {
    console.log("Test");
};
```
هنا لو كتبنا:

`fun.constructor('console.log("XSS")');`
الـ Constructor هينشئ Function جديدة تحتوي على الكود اللي مررناه، لكن لسه مش هيتم تنفيذها.

طيب إزاي ننفذها؟

`fun.constructor('console.log("XSS")')();`
هنا أضفنا قوسين في النهاية عشان نستدعي الـ Function الجديدة مباشرة.

يعني قدرنا نمرر كود للـ Function Constructor، ونخليها تنشئ Function جديدة تحتوي على الكود ده، وبعد كده نستدعيها.

### خامسًا: إزاي نعرف الـ Functions الموجودة في الموقع؟

طيب دلوقتي هنعوز نعرف إيه هي الـ Functions الموجودة في الـ Scope الخاص بـ AngularJS.

هنفتح السورس كود بتاع الصفحة ونشوف أي عنصر HTML وناخد الـ ID بتاعه.

مثال على كده:

\<p id="pr">Example\</p>

الـ Paragraph ده الـ ID بتاعه pr، فهنكتب في الـ Console الكود ده:

`var scope = angular.element(document.getElementById('pr')).scope();`
كده قدرنا نوصل للـ Scope المرتبط بالعنصر، بشرط إن العنصر يكون تابع لـ AngularJS وإن معلومات الـ Scope متاحة.

لو مثلًا ملقيناش ID هنبحث عن Class.

مثال:

\<p class="blog-post">Example\</p>

هنكتب:

`var scope = angular.element(document.querySelector('.blog-post')).scope();`
وبعد كده هنكتب:

scope.

وهتلاقي اقتراحات بالـ Properties والـ Functions الموجودة في الـ Scope، ومن ضمنها Functions بيبدأ اسمها بـ $.

مثلاً:

scope.$eval

أو:

scope.$on

الاتنين دول Methods موجودة في AngularJS Scope.

ملحوظة: ظهور الـ Scope بيعتمد على إعدادات Debugging في AngularJS، ومش شرط كل عنصر HTML يكون مرتبطًا بـ Scope.

### سادسًا: تطبيق الكلام ده على الـ Payload

البايلود المستخدم في اللاب:

`{{$on.constructor('alert(1)')()}}`
خلينا نفهمه جزء جزء.

**أولًا:**

`{{ }}`
فتحنا الأقواس دي عشان AngularJS تتعرف إن دي AngularJS Expression وتقوم بتقييمها.

**ثانيًا:**

$on

اخترنا الـ Function اللي هي $on، وهي Method موجودة في AngularJS Scope.

**ثالثًا:**

.constructor

هنا وصلنا للـ Function Constructor الخاص بالـ $on، وبما إن $on عبارة عن Function فالـ Constructor الخاص بيها هو Function.

**رابعًا:**

`('alert(1)')`
هنا مررنا الكود اللي عايزين الـ Function الجديدة تنفذه.

الـ Function Constructor هتنشئ Function جديدة محتواها:

alert(1);

**خامسًا:**

()

أضفنا القوسين في النهاية عشان نستدعي الـ Function الجديدة مباشرة.

وبالتالي الكود بالكامل:

`{{$on.constructor('alert(1)')()}}`
بكده قدرنا ننشئ Function جديدة تحتوي على الـ Payload ونستدعيها مباشرة، وبالتالي يتم تنفيذ الكود.

وبس كده يكون اللاب اتحل.

### الخلاصة

في اللاب ده اتعلمنا إزاي AngularJS بتتعامل مع الـ Expressions، وإزاي ممكن نصل إلى Function Constructor من خلال Function موجودة داخل الـ Scope.

كمان فهمنا الفرق بين إنشاء Function جديدة واستدعائها، وإزاي نجمع المفاهيم دي مع بعض لفهم الـ Payload المستخدم في اللاب.

**أهم حاجة: متحفظش الـ Payload وخلاص، حاول تفهم كل جزء فيه؛ لأن فهم الفكرة هو اللي هيساعدك تتعامل مع سيناريوهات مختلفة بعد كده.**

### References

❤ — المقاله حسنتها من خلال AI
