# humanpen-mcp

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-mcp/blob/master/LICENSE)
[![MCP](https://img.shields.io/badge/Model_Context_Protocol-stdio-000000.svg)](https://modelcontextprotocol.io)
[![Node](https://img.shields.io/badge/node-%3E%3D18-339933.svg)](https://nodejs.org)

[English](https://github.com/humanpen/humanpen-mcp/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-mcp/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-mcp/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-mcp/blob/master/README.ko.md) · [Español](https://github.com/humanpen/humanpen-mcp/blob/master/README.es.md) · [Français](https://github.com/humanpen/humanpen-mcp/blob/master/README.fr.md) · [Deutsch](https://github.com/humanpen/humanpen-mcp/blob/master/README.de.md) · [Português](https://github.com/humanpen/humanpen-mcp/blob/master/README.pt.md) · [Italiano](https://github.com/humanpen/humanpen-mcp/blob/master/README.it.md) · العربية

[الموقع الرسمي](https://humanpen.net) · [الأسعار](https://humanpen.net/pricing) · [وثائق المطورين](https://humanpen.net/developers)

> **الكلمات المفتاحية:** أنسنة نصوص الذكاء الاصطناعي، ai humanizer، خادم mcp server، بروتوكول سياق النموذج model context protocol، كشف الذكاء الاصطناعي Turnitin، خفض نسبة الذكاء الاصطناعي، humanize ai text، تجاوز كشف الذكاء الاصطناعي، أنسنة ملفات docx، إعادة صياغة المحتوى بالذكاء الاصطناعي، أداة كتابة أكاديمية، claude mcp، cursor mcp، تقرير iThenticate

**أنسِن ما تم رصده، وحافظ على الباقي كما هو.** خادم MCP لمنصة [HumanPen](https://humanpen.net) — أداة لأنسنة النصوص على مستوى المستند الكامل، قادرة على أنسنة مستند بأكمله، أو إعادة صياغة فقرات يحددها المستخدم، أو استهداف المقاطع المرصودة تلقائياً من تقرير كشف الذكاء الاصطناعي في Turnitin / iThenticate، مع تعديل ملفات `.docx` / `.pptx` في مكانها مع الحفاظ على التنسيق والجداول والصور والاستشهادات والمعادلات. كما يحوّل الاستشهادات بين 12 نمطاً، ويختصر المستندات وفق ميزانية كلمات محددة، ويترجم بين 12 لغة.

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

## الميزات

- **إعادة صياغة انتقائية بناءً على تقرير الكشف** — استورد تقرير الكتابة بالذكاء الاصطناعي من Turnitin / iThenticate لتحديد المقاطع المرصودة بدقة؛ ولن يُمس المحتوى غير المرصود إطلاقاً
- **الصيغة نفسها دخولاً وخروجاً** — يعود ملف DOCX كملف DOCX، وملف PPTX كملف PPTX؛ مع بقاء التنسيق والجداول والصور والمعادلات سليمة والملف قابلاً للتعديل بالكامل
- **الحفاظ على البنية الأكاديمية** — تُعامل الاستشهادات المتنية، وقوائم المراجع، والحواشي السفلية، وحقول جدول المحتويات، والإحالات المرجعية، وترقيم الأشكال، والمعادلات، والتنسيقات الخاصة كعناصر محمية
- **دون حقن أخطاء لغوية** — يعيد بناء المعنى والتركيب النحوي لتغيير الأسلوب؛ ولا يضيف أبداً أخطاءً نحوية أو إملائية أو جملاً ركيكة كحيلة لتجاوز الكشف
- **مستندات كاملة الطول** — لا يوجد حد أقصى لعدد الكلمات في المدخل؛ يمكن رفع ملف واحد يصل حجمه إلى 100 ميغابايت دون تقسيمه إلى مربعات نصية
- **متابعة مجانية عند الحاجة** — هل لا تزال هناك مقاطع مرصودة؟ أعد الأنسنة مجاناً بتقرير جديد حتى تنخفض نسبة الذكاء الاصطناعي إلى `*` أو 0%
- **التحكم في عدد الكلمات (تجريبي)** — حدّد نطاقاً أدنى وأقصى لعدد الكلمات لإبقاء المخرجات ضمن الطول المستهدف
- **الدفع مقابل ما يُعاد صياغته فقط** — تُحتسب التكلفة على الكلمات التي تغيرت فعلياً لا على المستند بأكمله؛ المهام الفاشلة والملغاة لا تكلّف شيئاً؛ والأرصدة لا تنتهي صلاحيتها

## الحصول على مفتاح API

أنشئ حساباً عبر <https://humanpen.net> ثم أنشئ مفتاحاً عبر
<https://humanpen.net/settings/api-keys>. تبدأ الحسابات الجديدة برصيد مجاني،
يكفي لتمرير مستند عبر الأداة ومعاينة النتيجة.

يُحفظ المفتاح في متغير بيئة، ولا يُوضع أبداً في رابط URL؛ لأن الروابط تنتهي في
سجلات الخادم، وسجلات الوكيل (proxy)، وسجل الطرفية، ولقطات الشاشة.

## التثبيت

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

الخيار `-s user` يثبته في جميع المشاريع. النطاق الافتراضي هو `local`، الذي
يحمل الخادم في المجلد الذي شغّلت منه الأمر فقط — ما يجعله يبدو وكأن التثبيت
معطّل في أول مرة تفتح فيها Claude Code من مجلد آخر.

إذا كان إصدارك يرفض `-e` ([مُبلّغ عنه في المستودع الرسمي](https://github.com/anthropics/claude-code/issues/62332))، فاستخدم صيغة JSON:

```bash
claude mcp add-json humanpen -s user '{"command":"npx","args":["-y","humanpen-mcp"],"env":{"HUMANPEN_API_KEY":"hp_your_key"}}'
```
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

في الملف `~/.codex/config.toml`:

```toml
[mcp_servers.humanpen]
command = "npx"
args = ["-y", "humanpen-mcp"]
env = { HUMANPEN_API_KEY = "hp_your_key" }
```
</details>

<details>
<summary><b>CodeBuddy / WorkBuddy</b></summary>

```bash
codebuddy mcp add --scope user humanpen -- npx -y humanpen-mcp
```

كما يقرأ `${VAR}` داخل إعداداته، لذا يمكن إبقاء المفتاح في متغيرات البيئة
بدلاً من وضعه في الملف:

```json
{ "mcpServers": { "humanpen": {
  "command": "npx", "args": ["-y", "humanpen-mcp"],
  "env": { "HUMANPEN_API_KEY": "${HUMANPEN_API_KEY}" }
} } }
```

استخدم `~/.codebuddy/.mcp.json` لجميع المشاريع، أو `<project>/.mcp.json` لمشروع واحد.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

يدعم أمر `gemini mcp add`، لكن ترتيب المعاملات يختلف بين الإصدارات — شغّل
`gemini mcp add --help` واتبع صيغة الاستخدام المطبوعة. مرّر المفتاح عبر
`-e HUMANPEN_API_KEY=...` والنطاق عبر `-s user`؛ إذ إن النطاق الافتراضي هو
`project`، وهو يقتصر على المجلد الذي شغّلته فيه فقط.
</details>

<details>
<summary><b>Claude Desktop</b></summary>

في الملف `claude_desktop_config.json`. **استخدم المسار المطلق لأمر `npx`** — شغّل
`which npx` والصق النتيجة: لأن نظام التشغيل يشغّل تطبيقات سطح المكتب بمتغير
`PATH` مختصر، وغالباً لا يتم العثور على الاسم المختصر الذي يعمل في طرفيتك،
والعرض الوحيد للمشكلة هو أن الأدوات لا تظهر إطلاقاً.

```json
{
  "mcpServers": {
    "humanpen": {
      "command": "npx",
      "args": ["-y", "humanpen-mcp"],
      "env": { "HUMANPEN_API_KEY": "hp_your_key" }
    }
  }
}
```
</details>

<details>
<summary><b>Cursor / Windsurf / Cline</b></summary>

تقرأ الثلاثة الصيغة نفسها — Cursor في `.cursor/mcp.json`، وWindsurf في
`~/.codeium/windsurf/mcp_config.json`، وCline في لوحة إعدادات MCP الخاصة به:

```json
{
  "mcpServers": {
    "humanpen": {
      "command": "npx",
      "args": ["-y", "humanpen-mcp"],
      "env": { "HUMANPEN_API_KEY": "hp_your_key" }
    }
  }
}
```
</details>

<details>
<summary><b>OpenCode</b></summary>

في الملف `opencode.json` — تختلف أسماء المفاتيح قليلاً عن البقية:

```json
{
  "mcp": {
    "humanpen": {
      "type": "local",
      "command": ["npx", "-y", "humanpen-mcp"],
      "environment": { "HUMANPEN_API_KEY": "hp_your_key" }
    }
  }
}
```
</details>

<details>
<summary><b>VS Code</b> — يُبقي المفتاح خارج ملف الإعدادات</summary>

```json
{
  "mcp": {
    "inputs": [
      { "type": "promptString", "id": "humanpenKey", "description": "HumanPen API key", "password": true }
    ],
    "servers": {
      "humanpen": {
        "command": "npx",
        "args": ["-y", "humanpen-mcp"],
        "env": { "HUMANPEN_API_KEY": "${input:humanpenKey}" }
      }
    }
  }
}
```

يطلب VS Code المفتاح مرة واحدة ويخزنه في مخزن الأسرار الآمن لديه، فلا يظهر
أبداً في ملف قد ترفعه إلى مستودع Git.
</details>

<details>
<summary><b>من الشيفرة المصدرية</b>، أو قبل صدور حزمة npm</summary>

```bash
git clone https://github.com/humanpen/humanpen-mcp
cd humanpen-mcp && npm install && npm run build
```

بعدها وجّه عميلك إلى `node /path/to/humanpen-mcp/dist/index.js` بدلاً من
`npx -y humanpen-mcp`.
</details>

يعمل مع أي عميل MCP: فهو خادم stdio بسيط يُشغّل بالأمر
`npx -y humanpen-mcp` مع وجود `HUMANPEN_API_KEY` في بيئته.

## الأدوات

| الأداة | الوظيفة | الرصيد |
| --- | --- | --- |
| `humanize_document` | إعادة صياغة ملف `.docx`/`.pptx` ليبدو مكتوباً بأسلوب بشري ويحقق نتيجة أقل في كواشف الذكاء الاصطناعي. يقبل اختيارياً تقرير كشف، أو فقرات تحددها لإعادة صياغتها فقط. يمكن ضبط الطول بنطاق كلمات للمستند كله، أو بنطاقات لكل فقرة (تجريبي — تقييد الكلمات يُضعف خفض نسبة الذكاء الاصطناعي). | نعم |
| `free_rehumanize` | استكمال مهمة `humanize_document` منتهية **مجاناً**: ارفع تقرير كشف جديداً لنتيجتها ليُعاد صياغة المقاطع التي ما زالت مرصودة فقط. مرة واحدة لكل مهمة، بحد يومي؛ ويجب أن يطابق التقرير تلك النتيجة. | مجاني |
| `fix_citations` | تحويل الاستشهادات المتنية وقائمة المراجع إلى APA 7 أو MLA 9 أو Harvard أو Chicago أو IEEE أو Vancouver أو GB/T 7714 أو AMA أو ACS أو OSCOLA. دون المساس بنص المتن. | نعم |
| `condense_document` | تقليص ملف `.docx` إلى عدد كلمات مستهدف، أو تقليص فقرات محددة فقط ولكلٍ منها ميزانيته الخاصة، مع الحفاظ على البنية والاستشهادات. يتم الاختصار بإعادة صياغة الجمل، أو بحذف الجمل منخفضة القيمة بالكامل مع إبقاء الباقي حرفياً. | نعم |
| `translate_document` | ترجمة ملفات `.docx`/`.pdf`/`.pptx`/`.xlsx`/`.epub`/`.html`/`.txt` بين 12 لغة، مع الحفاظ على التخطيط والتنسيق. | نعم |
| `read_detection_report` | قراءة تقرير Turnitin أو iThenticate للكتابة بالذكاء الاصطناعي: النسبة الإجمالية للذكاء الاصطناعي، وعدد الكلمات المرصودة، وكل مقطع مرصود مع عدد كلماته. | مجاني |
| `check_job` | الاستعلام عن حالة مهمة وتنزيل نتيجتها. | مجاني |
| `list_jobs` | عرض مهام المستندات الخاصة بك، الأحدث أولاً، مع حالتها وتكلفتها من الرصيد. | مجاني |
| `cancel_job` | إلغاء مهمة في قائمة الانتظار أو قيد التنفيذ؛ وتُعاد أرصدتها المحجوزة. | مجاني |
| `retry_job` | إعادة تشغيل مهمة فاشلة أو ملغاة بالإعدادات نفسها. | نعم |
| `get_credit_balance` | الرصيد المتبقي. | مجاني |
| `start_project` | تسليم مهمة بحثية أو تحليل بيانات أو كتابة كاملة لوكلاء HumanPen السحابيين، مع ملفات محلية كمدخلات: يناقشون معك نطاق العمل، ويقترحون خطة، وينفذونها، ويراجعونها، ويسلمون الملفات. يتطلب مفتاحاً منشأً مع تفعيل خيار **Research projects**. | بمجرد تأكيد الخطة |
| `get_project` | موقف المشروع الحالي: ما يحتاجه منك، أو الأسئلة الاستيضاحية أو الخطة، وآخر رسالة من الوكلاء، والمخرجات المسلمة. | مجاني |
| `wait_for_project` | الانتظار حتى يحتاج المشروع تدخلك أو ينتهي. | مجاني |
| `act_on_project` | تأكيد الخطة، أو الإجابة عن الأسئلة، أو شحن الرصيد، أو استلام العمل كما هو، أو الإيقاف المؤقت، أو الاستئناف، أو الإلغاء، أو تقديم ملاحظات. | عند التأكيد أو الشحن |
| `message_project` | مراسلة الوكلاء مع إرفاق ملفات: لتزويدهم بسياق إضافي، أو طلب تعديلات بعد التسليم (جولة جديدة). يقرؤونها أثناء العمل بعد الخطوة التي يعملون عليها؛ و`deliver_now` يسلمها لهم فوراً. | نعم |
| `download_delivery` | حفظ نسخة مُسلّمة كملف zip. | مجاني |
| `rename_project` | منح المشروع اسماً جديداً. يقبل `start_project` أيضاً معامل `title`؛ ومن دونه يُشتق اسم من نص الطلب. | مجاني |
| `list_projects` | مشاريعك، الأحدث أولاً، مع حالتها وما يحتاجه كل منها منك: مفيدة للعثور على مشروع بدأته في محادثة أخرى. | مجاني |
| `delete_project` | حذف مشروع مع ملفاته ومخرجاته، وإيقاف أي عمل جارٍ. لا يمكن التراجع عن هذا الإجراء. | مجاني؛ تُسوّى الأرصدة المحجوزة حسب الاستخدام الفعلي |

## ثلاث نقاط تستحق المعرفة

**تستغرق المهام دقائق، أما استدعاءات الأداة فلا.** تنتظر كل عملية قرابة 55 ثانية
— وهو وقت يكفي لمعظم المستندات — ثم تعيد `job_id` مع تنبيه لاستدعاء
`check_job`. يستمر العمل على الخادم في كل الأحوال؛ ولا يضيع أي شيء عند
عودة الأداة مبكراً.

**يمكن أن تكون قيمة `ai_percent` مساوية لـ `null`، وغالباً ما يكون ذلك خبراً ساراً.** يطبع Turnitin
علامة `*` بدلاً من رقم عندما تكون نسبة الكتابة بالذكاء الاصطناعي **أقل من 20%** — إذ يمتنع عن
تحديد رقم في هذا النطاق لكثرة الإيجابيات الكاذبة فيه. لذا فإن `null` تعني
"أقل من 20%، ولن يفصح Turnitin عن أكثر من ذلك"، وليست أبداً "0%" ولا "لا توجد نتيجة".

**المشروع البحثي يستأذن قبل الإنفاق.** تعود إليك خطة المشروع لتؤكدها عبر
`act_on_project` (وعندها يُحتسب الرصيد حسب الاستخدام الفعلي؛ ولا يوجد سعر مسبق)، ما لم تبدأه مع تفعيل `autonomy` وتحديد سقف `max_credits` تقبل إنفاقه: عندئذ يعتمد تلقائياً
الخطط المناسبة، ويجيب بالإجابات الموصى بها، ويواصل العمل ذاتياً دون تجاوز ذلك السقف للمشروع
بأكمله. يستغرق المشروع من دقائق إلى ساعات؛ وتنتظر `wait_for_project` قرابة 55 ثانية في كل مرة، لذا أعد استدعاءها
حتى يحتاج المشروع إليك أو يكتمل.

## أسئلة شائعة

**هل سيخفض هذا درجة الذكاء الاصطناعي في Turnitin؟**
غالباً إلى أقل من 20% من الجولة الأولى باستخدام وضع `balanced` — وهو الحد الذي
يطبع دونه Turnitin علامة `*` بدلاً من رقم. وإن لم ينخفض كفاية، أعد تمرير النتيجة مع
التقرير الجديد؛ ولن يُعاد صياغة سوى المقاطع التي بقيت مرصودة.

**هل يعمل مع iThenticate أيضاً؟**
نعم — مرّر أياً من التقريرين، إذ يتم التعرف على الصيغة تلقائياً من الملف.

**هل يُرسل مستندي إلى النموذج اللغوي؟**
لا. ترفع الأداة الملف وتعيد مسار النتيجة فقط. البحث المكوّن من 40 صفحة لا يستهلك أي tokens.

## سياسة الخصوصية

تُرفع المستندات التي تمررها للأداة عبر HTTPS إلى واجهة برمجة تطبيقات HumanPen
(`api.humanpen.net`) لمعالجتها؛ وتُكتب النتائج مباشرةً على قرصك، بينما
تُحفظ الملفات المعالجة على الخادم قرابة 7 أيام لكي تتمكن أدوات `check_job` و`retry_job`
وجولة الأنسنة المجانية من الوصول إليها. لا يدخل محتوى المستندات في سياق النموذج إطلاقاً.
السياسة الكاملة — ما يُجمع، ومدة الاحتفاظ، وكيفية التواصل معنا —
متاحة عبر <https://humanpen.net/legal/privacy>.

## التطوير

```bash
npm install
npm run build
HUMANPEN_API_KEY=hp_... node selftest.mjs sample.docx report.pdf
```

يشغّل `selftest.mjs` الخادم المبني ويتخاطب معه عبر JSON-RPC على stdio كما يفعل
العميل الحقيقي تماماً — للتحقق من البروتوكول، وتسجيل الأدوات، ونظافة stdout،
وإتمام مهمة كاملة من البداية إلى النهاية، وليس مجرد التحقق من عودة الدوال. يتطلب مفتاحاً
فعّالاً ويستهلك رصيداً، لذا فهو فحص يسبق الإصدار وليس خطوة في CI.

## الروابط

- [وثائق API](https://api.humanpen.net/v1/docs.md) ·
  [مخطط OpenAPI](https://api.humanpen.net/v1/openapi.json)
- [humanpen-skill](https://github.com/humanpen/humanpen-skill) — العمليات نفسها
  بصيغة Agent Skill، إن كنت تفضّل عدم تشغيل خادم
- [humanpen.net](https://humanpen.net)

Apache-2.0
