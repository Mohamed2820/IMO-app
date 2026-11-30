# IMO

**English** | [العربية](#العربية)

IMO is a small living companion for your Android phone. It floats over other apps as a little face, listens on your device, thinks with a text-only cloud brain, and talks back in Egyptian Arabic. The face changes expression with its mood.

> The source code is private. This repository holds the downloadable app and its documents only. See [LICENSE](LICENSE).

## What it does
- Floating face bubble over other apps. Full-screen face inside the app.
- A green border shows while IMO is speaking (on the bubble edge, or the screen edge in the app).
- Say "ايمو" followed by what you want. IMO answers out loud.
- Many expressions, blended by mood.

## Privacy in one paragraph
Your voice is turned into text **on your phone**. Only that text (plus IMO's built-in personality prompt) is sent to Cloudflare Workers AI. No audio, no images, no location, no daily log is sent. See [PRIVACY.md](PRIVACY.md).

## Install
See [USER-GUIDE.md](USER-GUIDE.md). Terms: [TERMS.md](TERMS.md).

## Status (honest list)
Working in CI: the app builds and its unit tests pass. **Not yet verified on a real phone:** install, the floating bubble, offline Arabic recognition, the Egyptian Arabic voice, answering while the screen is locked, battery use. Local Whisper speech recognition and camera vision are planned, not built.

## Protection
The release build is shrunk and name-obfuscated. No key or token is inside the app: you paste your own token on first launch and it is stored encrypted in the Android Keystore. Any APK can be taken apart, so the real protection is that no secret lives in it.

---

## العربية

IMO رفيق صغير حي على موبايلك الأندرويد. بيطفو فوق التطبيقات على شكل وش صغير، وبيسمعك على الجهاز نفسه، وبيفكر بمخ سحابي بيستقبل نص بس، وبيرد عليك بالمصري. وشه بيتغير حسب مزاجه.

> الكود المصدري خاص. الريبو ده فيه التطبيق للتحميل والمستندات بس. شوف [LICENSE](LICENSE).

## بيعمل إيه
- وش عايم فوق التطبيقات، وشاشة كاملة جوه التطبيق.
- إطار أخضر بيظهر وهو بيتكلم (على حافة الفقاعة، أو حافة الشاشة جوه التطبيق).
- قول "ايمو" وبعدها طلبك، وهيرد بصوت.
- تعبيرات كتير بتتمزج حسب المزاج.

## الخصوصية في سطرين
صوتك بيتحول لنص **على موبايلك**. النص ده بس (مع شخصية IMO الجاهزة) بيروح لـ Cloudflare Workers AI. مفيش صوت ولا صور ولا موقع ولا سجل يومي بيتبعت. التفاصيل في [PRIVACY.md](PRIVACY.md).

## التثبيت
[USER-GUIDE.md](USER-GUIDE.md). الشروط: [TERMS.md](TERMS.md).

## الحالة (بصراحة)
شغال في الـ CI: التطبيق بيتبني واختبارات الوحدة بتنجح. **لسه ما اتجربش على موبايل حقيقي:** التثبيت، الفقاعة العايمة، التعرف العربي بدون إنترنت، الصوت المصري، الرد والشاشة مقفولة، استهلاك البطارية. Whisper المحلي والرؤية بالكاميرا مخطط لهم ولسه ما اتعملوش.

## الحماية
نسخة الإصدار متصغرة وأسماؤها مشوشة. مفيش أي مفتاح أو توكن جوه التطبيق: انت بتلصق التوكن بتاعك أول مرة وبيتخزن مشفر في Android Keystore. أي APK ممكن يتفكك، فالحماية الحقيقية إن مفيش أسرار جواه.
