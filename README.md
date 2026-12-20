# 🎬 Stickman Video Director — Web Tool

[English](#english) · [العربية](#العربية)

---

## English

A bilingual (Arabic / English) single-page web tool that turns any idea or script into a **one-minute stickman video package**:

1. An English **voiceover**
2. A **six-scene director's plan** you can review and revise
3. **Six ready-to-use prompts** for a video model (Gemini Omni Flash), plus music, sound-effect, continuity and stitching guidance

It is a web adaptation of the open-source [Stickman Video Director](https://github.com/kaomei/stickman-video-director) Skill (MIT), which was originally designed to run inside AI assistants such as Codex or Claude Code.

### How it works

| Step | What you do | What you get |
|------|-------------|--------------|
| 1 | Paste your copy or idea, pick a visual style and tone | A voiceover and a six-scene plan |
| 2 | Review the plan, optionally add revision notes and regenerate | An approved plan (the approval checkpoint) |
| 3 | Click **Approve & generate prompts** | Six scene prompts + BGM, SFX, continuity and stitching notes |

You can copy each prompt individually, copy everything, or download the whole package as `stickman-video-package.md`.

### Visual styles

Cozy storytelling · Minimal hand-drawn · Prehistoric cave · Amber noir · Modern pop

### Tech notes

- Single self-contained file: `stickman-director.html` (no build step, no dependencies)
- AI generation uses the Claude artifact runtime `sample` capability; downloads use the `downloads` capability
- UI language toggles between Arabic (RTL) and English (LTR); light and dark themes follow the system setting

### Running it

- **Inside Claude:** open the published artifact while signed in. The first generation asks for consent.
- **Self-hosting:** the page relies on `window.claude`, which only exists inside Claude artifacts. To host it on your own domain, replace the `ask()` function in the script with a call to your own backend that forwards the prompt to an LLM API and returns parsed JSON. Never put an API key in client-side code.

### Limitations

- It produces text only. Video generation happens in your video model, and you stitch the clips yourself.
- The logic is based on the public description of the original Skill, not a line-by-line port of its `SKILL.md`. Paste the original rules into the prompt builders (`planPrompt`, `packPrompt`) for closer fidelity.
- Output is AI-generated and may need human review.

### Credits & license

Based on [kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director) (MIT). This adaptation is released under the MIT License.

---

## العربية

أداة ويب ثنائية اللغة (عربي / إنجليزي) في صفحة واحدة، تحوّل أي فكرة أو نص إلى **حزمة فيديو بالأعواد مدتها دقيقة**:

1. **تعليق صوتي** بالإنجليزية
2. **خطة إخراج من 6 مشاهد** يمكنك مراجعتها وتعديلها
3. **6 Prompts جاهزة** لنموذج الفيديو (Gemini Omni Flash)، مع إرشادات الموسيقى والمؤثرات والاستمرارية والدمج

وهي نسخة ويب من مشروع [Stickman Video Director](https://github.com/kaomei/stickman-video-director) مفتوح المصدر (MIT)، الذي صُمم أصلاً للعمل داخل مساعدات الذكاء الاصطناعي مثل Codex و Claude Code.

### طريقة العمل

| الخطوة | ما تفعله | ما تحصل عليه |
|--------|----------|--------------|
| 1 | تلصق نصك أو فكرتك وتختار النمط والنبرة | تعليق صوتي وخطة من 6 مشاهد |
| 2 | تراجع الخطة، وتكتب ملاحظات وتعيد التوليد إن أردت | خطة معتمدة (نقطة الموافقة) |
| 3 | تضغط **اعتمد وولّد الـ Prompts** | 6 Prompts + الموسيقى والمؤثرات والاستمرارية والدمج |

يمكنك نسخ كل Prompt على حدة، أو نسخ الكل، أو تنزيل الحزمة كاملة في ملف `stickman-video-package.md`.

### الأنماط البصرية

قصصي دافئ · رسم يدوي بسيط · العصر الحجري · نوار عنبري · عصري ملوّن

### ملاحظات تقنية

- ملف واحد مستقل: `stickman-director.html` (بدون بناء أو اعتماديات)
- التوليد يعتمد على قدرة `sample` في بيئة Claude، والتنزيل على قدرة `downloads`
- الواجهة تبدّل بين العربية (من اليمين لليسار) والإنجليزية، والمظهر الفاتح والداكن يتبعان إعدادات الجهاز

### التشغيل

- **داخل Claude:** افتح الأداة وأنت مسجّل الدخول. يظهر طلب موافقة عند أول توليد.
- **الاستضافة الذاتية:** تعتمد الصفحة على `window.claude` الموجود فقط داخل Claude. لاستضافتها على نطاقك، استبدل الدالة `ask()` في السكربت باستدعاء لخادمك الخلفي الذي يرسل الطلب إلى واجهة نموذج لغوي ويعيد JSON. لا تضع مفتاح API في كود المتصفح أبداً.

### القيود

- الأداة تنتج نصوصاً فقط. توليد الفيديو يتم في نموذج الفيديو، ودمج المقاطع يتم يدوياً.
- المنطق مبني على الوصف العام للأداة الأصلية وليس نقلاً حرفياً لملف `SKILL.md`. لمطابقة أدق، أضف قواعده الأصلية إلى الدالتين `planPrompt` و `packPrompt`.
- المحتوى مولَّد بالذكاء الاصطناعي وقد يحتاج مراجعة بشرية.

### الشكر والترخيص

مبنية على [kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director) (MIT). هذه النسخة المعدّلة مرخّصة بترخيص MIT.
