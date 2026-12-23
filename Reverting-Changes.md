# Reverting Changes

There are four ways to undo what YatoTweak changed. Start with the first one.

## 1. Undo from the app

1. Open **Custom Mode** and go to the changes page.
2. Turn on **Detect applied tweaks**. The changes that are on now get ticked.
3. Untick what you want to undo, then apply.

Unticking undoes the system change, but it does not reinstall removed apps.

## 2. Restore a backup

Click **Restore a backup** on the home page and pick a copy you saved with **Save my settings**, or the one saved automatically before an earlier run. The restore window lists what it will put back and what it cannot.

## 3. System restore point

YatoTweak creates a new restore point before every apply. To use it, search Windows for **Create a restore point**, click **System Restore** and pick the point made by YatoTweak. This undoes every system change since that moment, not only YatoTweak's.

## 4. By hand

A backup cannot put these back, because they are not plain registry settings:

- **Removed apps**: reinstall them from the Microsoft Store.
- **Pinned apps removed from Start**: pin them again, or restore a Start menu backup from the restore window if you saved one.
- **Widgets**: this change cannot be undone from the app. Install **Windows Web Experience Pack** from the Microsoft Store, then turn Widgets on in Settings, Personalization, Taskbar.
- **Microsoft Store suggestions in search**: undo it from the app as in step 1.
- **Windows Sandbox and WSL**: undo them from the app, or untick them in **Turn Windows features on or off**.
- **Power plans**: undo from the app, or pick **Balanced** in Control Panel, Power Options.
- **Network card and Wi-Fi settings**: undo from the app. It resets only the settings that still hold the value YatoTweak set.

---

<div dir="rtl">

# التراجع عن التغييرات

هناك أربع طرق لإرجاع ما غيّره YatoTweak، فابدأ بالأولى.

## ١. التراجع من البرنامج

1. افتح **الوضع المخصص** وانتقل إلى صفحة التغييرات.
2. فعّل **اكتشاف التعديلات المطبّقة**، فتُحدَّد التغييرات المطبّقة الآن.
3. ألغِ تحديد ما تريد التراجع عنه، ثم طبّق.

إلغاء التحديد يتراجع عن التغيير في النظام، لكنه لا يعيد تثبيت التطبيقات المحذوفة.

## ٢. استرجاع نسخة

اضغط **استرجاع نسخة** في الصفحة الرئيسية، واختر نسخة حفظتها بزر **حفظ إعداداتي**، أو النسخة التي حُفظت تلقائياً قبل تشغيل سابق. وتعرض نافذة الاسترجاع ما ستُرجعه وما لا تستطيع إرجاعه.

## ٣. نقطة استعادة النظام

ينشئ YatoTweak نقطة استعادة جديدة قبل كل تطبيق. لاستخدامها ابحث في ويندوز عن **إنشاء نقطة استعادة**، واضغط **استعادة النظام**، واختر النقطة التي أنشأها YatoTweak. وهذا يُرجع كل تغيير في النظام منذ تلك اللحظة، لا تغييرات YatoTweak وحدها.

## ٤. يدوياً

النسخة الاحتياطية لا تستطيع إرجاع ما يلي، لأنه ليس إعدادات عادية في السجل:

- **التطبيقات المحذوفة**: أعد تثبيتها من متجر مايكروسوفت.
- **التطبيقات المثبتة التي أُزيلت من قائمة ابدأ**: ثبّتها من جديد، أو استرجع نسخة قائمة ابدأ من نافذة الاسترجاع إن كنت حفظتها.
- **الأدوات المصغّرة**: لا يمكن التراجع عن هذا التغيير من البرنامج. ثبّت **Windows Web Experience Pack** من متجر مايكروسوفت، ثم فعّل الأدوات المصغّرة من الإعدادات، ثم التخصيص، ثم شريط المهام.
- **اقتراحات تطبيقات المتجر في البحث**: تراجع عنها من البرنامج كما في الطريقة الأولى.
- **Windows Sandbox ونظام لينكس الفرعي**: تراجع عنهما من البرنامج، أو ألغِ تحديدهما في **تشغيل ميزات ويندوز أو إيقاف تشغيلها**.
- **خطط الطاقة**: تراجع عنها من البرنامج، أو اختر **متوازن** من لوحة التحكم ثم خيارات الطاقة.
- **إعدادات كرت الشبكة والواي فاي**: تراجع عنها من البرنامج، وهو لا يعيد إلا الإعدادات التي ما زالت على القيمة التي وضعها YatoTweak.

</div>
