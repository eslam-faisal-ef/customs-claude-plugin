# Customs Clearance — Claude plugin · إضافة التخليص الجمركي لـ Claude

[العربية](#العربية) · [English](#english)

---

<div dir="rtl">

## العربية

اربط Claude بحسابك في منصة **التخليص الجمركي** ([customssa.com](https://customssa.com)) وأدِر طلباتك بالمحادثة.

- **للعملاء:** تصفّح الخدمات والموانئ، أنشئ طلب تخليص، قارن عروض المخلّصين، اقبل العرض المناسب، تابع المدفوعات والاسترداد (قراءة فقط)، وتواصل مع المخلّص أو الدعم.
- **لمقدّمي الخدمة:** اعرض الطلبات المتاحة، قدّم عرضك أو عدّله، تابع طلباتك، أعلن إنجاز الطلب، واطّلع على رصيد المحفظة والأرباح (قراءة فقط).

### ما الذي لا يفعله المساعد

- **لا يدفع ولا يسترد ولا يسحب أموالاً.** المدفوعات والمحفظة للقراءة فقط. قبول العرض لا يعني الدفع؛ أكمل الدفع من التطبيق أو الموقع.
- **لا يطلب منك بيانات بطاقة أو حساب بنكي أو كلمة مرور أو رمز تحقق.** لا تكتبها في المحادثة أبداً.
- **يطلب تأكيدك قبل أي تعديل** (إنشاء طلب، قبول عرض، تقديم عرض، إرسال رسالة…).
- لا يرى إلا بيانات حسابك أنت، وضمن الصلاحيات التي وافقت عليها.

### التثبيت في Claude Code

1. أضف المتجر:

   ```text
   /plugin marketplace add eslam-faisal-ef/customs-claude-plugin
   ```

   > المستودع خاص حالياً: يعمل هذا الأمر لمن لديه صلاحية الوصول إلى المستودع على GitHub فقط، وسيعمل للجميع بعد جعله عاماً.

2. ثبّت الإضافة:

   ```text
   /plugin install customs-clearance@customs
   ```

3. اكتب `/mcp` واختر الخادم `customs-clearance` ثم **Authenticate**.
4. يفتح المتصفح صفحة الموافقة على customssa.com. سجّل الدخول برقم الجوال وكلمة المرور، راجع الصلاحيات، ثم اضغط **موافقة**.
5. ارجع إلى Claude Code واكتب مثلاً: «اعرض طلباتي» أو «ما الطلبات المتاحة لي اليوم؟».

من سطر الأوامر يمكن أيضاً:

```bash
claude plugin marketplace add eslam-faisal-ef/customs-claude-plugin
```

```bash
claude plugin install customs-clearance@customs
```

### الإضافة في claude.ai أو تطبيق Claude (سطح المكتب والجوال)

1. افتح **Settings ← Connectors ← Add custom connector**.
2. الاسم: `Customs Clearance`، والرابط:

   ```text
   https://api-prod.customssa.com/mcp
   ```

3. اضغط **Connect**، ثم سجّل الدخول ووافق على الصلاحيات في صفحة customssa.com.
4. فعّل الموصّل في المحادثة من قائمة الأدوات.

> لا تحتاج إلى أي مفتاح API أو Client ID؛ التسجيل يتم تلقائياً (OAuth 2.1 مع PKCE).

### الصلاحيات

تختار الصلاحيات في صفحة الموافقة. الصلاحية غير الممنوحة تجعل الأدوات المرتبطة بها غير متاحة.

| الصلاحية | ما تسمح به |
|---|---|
| `account:read` (إلزامية) | قراءة ملفك الشخصي، الدول، الخدمات، الموانئ، الإشعارات |
| `account:write` | تعديل الاسم والبريد والنبذة واللغة، وتعليم الإشعارات كمقروءة |
| `orders:read` | قراءة الطلبات والعروض وملفات المخلّصين وتقييماتهم |
| `orders:write` | للعميل: إنشاء/تعديل/إلغاء الطلب، قبول/رفض العروض، تأكيد الإنجاز، التقييم. لمقدّم الخدمة: تقديم/تعديل/سحب العروض، إنجاز/إلغاء/رفض الطلب |
| `payments:read` | قراءة المدفوعات والاسترداد، أو المحفظة والأرباح — **قراءة فقط** |
| `chat:read` | قراءة المحادثات وتذاكر الدعم |
| `chat:write` | إرسال رسائل نصية وفتح تذاكر دعم |

مدة رمز الوصول ساعة واحدة، ويتجدّد تلقائياً حتى 60 يوماً من آخر استخدام.

### إلغاء الربط

من الموقع: **الإعدادات ← التطبيقات المتصلة** ([customssa.com/ar/dashboard/settings/connected-apps](https://customssa.com/ar/dashboard/settings/connected-apps)) ثم **إلغاء الوصول**. يتوقف Claude عن الوصول فوراً. تغيير كلمة المرور أو حذف الحساب يلغي كل الروابط تلقائياً.

في Claude Code يمكن أيضاً حذف الرموز المحلية من `/mcp` باختيار الخادم `customs-clearance` ومسح المصادقة، وإزالة الإضافة بـ `/plugin uninstall customs-clearance@customs`.

### الاختبار على بيئة التطوير (للمطورين)

الإضافة تشير إلى بيئة الإنتاج. لتجربة خادم التطوير أضف خادماً باسم مختلف على مستوى المشروع، في ملف `.mcp.json` بجذر مشروعك:

```json
{
  "mcpServers": {
    "customs-clearance-dev": {
      "type": "http",
      "url": "https://api-dev.customssa.com/mcp"
    }
  }
}
```

أو من سطر الأوامر (نطاق محلي، لا يُشارك مع الفريق):

```bash
claude mcp add --transport http customs-clearance-dev https://api-dev.customssa.com/mcp --scope local
```

ملاحظة: Claude Code لا يستبدل خادم الإضافة لمجرد تطابق الاسم؛ يطابق خوادم الإضافات بالرابط. لذلك أوقف خادم الإنتاج من `/mcp` (أو عطّل الإضافة مؤقتاً بـ `/plugin`) أثناء الاختبار حتى لا تظهر الأدوات مرتين. ثم `/mcp` ← `customs-clearance-dev` ← **Authenticate** وسجّل الدخول بحساب تجريبي.

### الخصوصية والدعم

- سياسة الخصوصية: [customssa.com/ar/privacy-policy](https://customssa.com/ar/privacy-policy)
- الشروط والأحكام: [customssa.com/ar/terms](https://customssa.com/ar/terms)
- الدعم: من التطبيق أو الموقع، أو اطلب من Claude فتح تذكرة دعم.

</div>

---

## English

Connect Claude to your **Customs Clearance** account ([customssa.com](https://customssa.com)) and manage your work by chatting.

- **Clients:** browse services and ports, create a clearance order, compare provider offers, accept the one you want, follow payments and refunds (read-only), and chat with your provider or support.
- **Providers:** see available orders, submit or update offers, track your jobs, mark an order completed, and check wallet balance and earnings (read-only).

### What the assistant will not do

- **No paying, refunds or withdrawals.** Payments and wallet are read-only. Accepting an offer does not pay it; finish payment in the app or on the website.
- **It never asks for card, bank, password or one-time-code data.** Never type them into the chat.
- **It asks you to confirm before every change** (creating an order, accepting an offer, submitting an offer, sending a message…).
- It only sees your own account, within the permissions you approved.

### Install in Claude Code

1. Add the marketplace:

   ```text
   /plugin marketplace add eslam-faisal-ef/customs-claude-plugin
   ```

   > The repository is private for now: this command only works for people with access to the GitHub repo. It will work for everyone once the repo is made public.

2. Install the plugin:

   ```text
   /plugin install customs-clearance@customs
   ```

3. Run `/mcp`, select the `customs-clearance` server, then **Authenticate**.
4. Your browser opens the consent page on customssa.com. Sign in with your phone number and password, review the permissions, and click **Approve**.
5. Back in Claude Code, try "list my orders" or "what orders are available to me today?".

From the shell:

```bash
claude plugin marketplace add eslam-faisal-ef/customs-claude-plugin
```

```bash
claude plugin install customs-clearance@customs
```

### Add to claude.ai or the Claude app (Desktop and mobile)

1. Open **Settings → Connectors → Add custom connector**.
2. Name: `Customs Clearance`. URL:

   ```text
   https://api-prod.customssa.com/mcp
   ```

3. Click **Connect**, then sign in and approve the permissions on the customssa.com page.
4. Enable the connector in a chat from the tools menu.

> No API key or client ID is needed; registration is automatic (OAuth 2.1 with PKCE).

### Permissions (scopes)

You choose them on the consent page. Tools that need a scope you did not grant are unavailable.

| Scope | Allows |
|---|---|
| `account:read` (required) | Read your profile, countries, services, ports, notifications |
| `account:write` | Edit name, email, bio and language; mark notifications read |
| `orders:read` | Read orders, offers, provider profiles and reviews |
| `orders:write` | Client: create/update/cancel orders, accept/reject offers, confirm completion, review. Provider: submit/update/withdraw offers, complete/cancel/reject orders |
| `payments:read` | Read payments and refunds, or wallet and earnings — **read-only** |
| `chat:read` | Read chats and support tickets |
| `chat:write` | Send text messages and open support tickets |

Access tokens last 1 hour and refresh automatically for up to 60 days after last use.

### Revoke access

On the website: **Settings → Connected apps** ([customssa.com/en/dashboard/settings/connected-apps](https://customssa.com/en/dashboard/settings/connected-apps)) → **Revoke**. Claude loses access immediately. Changing your password or deleting your account revokes every connection.

In Claude Code you can also drop the local tokens from `/mcp` by selecting the `customs-clearance` server and clearing its authentication, and remove the plugin with `/plugin uninstall customs-clearance@customs`.

### Testing against dev (developers)

The plugin points at production. To try the dev server, add a server with a **different name** at project level, in `.mcp.json` at your project root:

```json
{
  "mcpServers": {
    "customs-clearance-dev": {
      "type": "http",
      "url": "https://api-dev.customssa.com/mcp"
    }
  }
}
```

Or from the shell (local scope, not shared with your team):

```bash
claude mcp add --transport http customs-clearance-dev https://api-dev.customssa.com/mcp --scope local
```

Note: Claude Code does not replace a plugin server just because a name matches; it matches plugin servers by URL. So disable the production server in `/mcp` (or disable the plugin in `/plugin`) while testing, so tools do not appear twice. Then `/mcp` → `customs-clearance-dev` → **Authenticate** and sign in with a test account.

### Privacy and support

- Privacy policy: [customssa.com/en/privacy-policy](https://customssa.com/en/privacy-policy)
- Terms: [customssa.com/en/terms](https://customssa.com/en/terms)
- Support: in the app or website, or ask Claude to open a support ticket.

### Repository layout

```text
.claude-plugin/marketplace.json            marketplace "customs"
plugins/customs-clearance/
  .claude-plugin/plugin.json               plugin manifest
  .mcp.json                                remote MCP server (HTTP + OAuth)
  skills/customs-client/SKILL.md           client workflow
  skills/customs-provider/SKILL.md         provider workflow
```

Validate before publishing:

```bash
claude plugin validate . && claude plugin validate plugins/customs-clearance --strict
```

## What this plugin runs, sends and fetches / ماذا تشغّل الإضافة وماذا ترسل

- **Runs:** nothing locally. No scripts, hooks or binaries. It contains only skills (Markdown) and one remote MCP server entry.
- **Connects to:** `https://api-prod.customssa.com/mcp` only (operated by Customs Clearance). Sign-in uses OAuth 2.1 on customssa.com; the plugin never sees your password.
- **Sends:** the tool arguments Claude chooses (for example an order id, a service and port for a new order, an offer id, a chat message you asked it to send).
- **Receives:** your own account data returned by those tools (profile, orders, offers, payment records read-only, chats, tickets).
- **Stores:** nothing in the plugin. Claude Code keeps the OAuth token in your system credential store. The server keeps a hashed token and an activity log (180 days). Revoke anytime: customssa.com → Settings → Connected apps.

- **التشغيل:** لا شيء على جهازك. لا سكربتات ولا hooks ولا ملفات تنفيذية؛ الإضافة تحتوي على مهارات (Markdown) وخادم MCP بعيد واحد فقط.
- **الاتصال:** فقط بـ `https://api-prod.customssa.com/mcp` التابع للتخليص الجمركي. تسجيل الدخول عبر OAuth 2.1 على customssa.com، ولا ترى الإضافة كلمة مرورك أبدًا.
- **ما يُرسَل:** مدخلات الأدوات التي يختارها Claude (مثل رقم الطلب، الخدمة والمنفذ لطلب جديد، رقم العرض، رسالة طلبت إرسالها).
- **ما يُستقبَل:** بيانات حسابك فقط التي تعيدها الأدوات (الملف الشخصي، الطلبات، العروض، سجلات المدفوعات للقراءة فقط، المحادثات، التذاكر).
- **ما يُحفَظ:** لا شيء داخل الإضافة. يحفظ Claude Code رمز الدخول في مخزن بيانات الاعتماد في نظامك، ويحفظ الخادم رمزًا مُجزّأً وسجل نشاط لمدة 180 يومًا. يمكنك إلغاء الوصول في أي وقت: customssa.com ← الإعدادات ← التطبيقات المتصلة.

## License

MIT — see [LICENSE](LICENSE).
