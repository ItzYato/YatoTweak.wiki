# FAQ

**Windows SmartScreen blocks the app.**
Click **More info**, then **Run anyway**. The app is not code-signed; signing costs money every year. All the code is in this repository.

**Why does it need administrator rights?**
Most changes are system settings that Windows only lets administrators change.

**Does it send my data anywhere?**
No. When it opens, it asks GitHub for the latest version number. The connection check talks to the test servers and to Cloudflare only when you run it.

**Where are my backups and logs?**
Backups: `%LOCALAPPDATA%\YatoTweak\Backups`, or wherever you saved them. Logs: `%LOCALAPPDATA%\YatoTweak\Logs`, or menu, then **Logs**.

**Does Gaming Mode remove the Store or Xbox?**
No. See [Gaming Mode](Gaming-Mode).

**Will the DNS switch lower my ping in games?**
No. DNS only affects how fast names are looked up, not the game connection. The connection check says this too.

**A Windows update undid my changes.**
Run the **After-update check** on the home page and re-apply them in one click.

**Something went wrong.**
See [Reverting Changes](Reverting-Changes). To report a bug, [open an issue](https://github.com/ItzYato/YatoTweak/issues) and attach the log.

---

<div dir="rtl">

# أسئلة شائعة

**«حماية ويندوز» تمنع تشغيل البرنامج.**
اضغط «مزيد من المعلومات» ثم «تشغيل على أي حال». البرنامج غير موقَّع رقمياً لأن التوقيع يكلّف مالاً كل سنة، وكل الكود موجود في هذا المستودع.

**لماذا يحتاج صلاحيات المسؤول؟**
لأن أغلب التغييرات إعدادات في النظام لا يسمح ويندوز بتغييرها إلا للمسؤول.

**هل يرسل بياناتي إلى أي مكان؟**
لا. عند فتحه يسأل GitHub عن رقم آخر إصدار فقط. وفحص الاتصال يتصل بخوادم الاختبار وبـ Cloudflare فقط حين تشغّله أنت.

**أين نسخي الاحتياطية وملف السجلات؟**
النسخ الاحتياطية في `%LOCALAPPDATA%\YatoTweak\Backups` أو حيث حفظتها. والسجلات في `%LOCALAPPDATA%\YatoTweak\Logs`، أو من القائمة ثم **السجلات**.

**هل يحذف وضع الألعاب المتجر أو Xbox؟**
لا. راجع صفحة [وضع الألعاب](Gaming-Mode).

**هل يخفّض تبديل الـ DNS البنق في الألعاب؟**
لا. الـ DNS يؤثر في سرعة البحث عن العناوين فقط، لا في اتصال اللعبة نفسه، وفحص الاتصال يقول ذلك أيضاً.

**تحديث ويندوز أرجع تغييراتي.**
شغّل **فحص بعد التحديث** من الصفحة الرئيسية، وأعد تطبيقها بضغطة واحدة.

**حدثت مشكلة.**
راجع صفحة [التراجع عن التغييرات](Reverting-Changes). وللإبلاغ عن مشكلة [افتح بلاغاً](https://github.com/ItzYato/YatoTweak/issues) وأرفق ملف السجلات.

</div>
