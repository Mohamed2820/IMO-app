# Privacy Policy / سياسة الخصوصية

Last updated: 2026-11-30. Owner: Mohamed Hisham.

## What stays on your phone
- Audio from the microphone. IMO only uses the Android on-device recognizer. If your phone does not have one, IMO does not listen. It never falls back to a cloud recognizer.
- Camera images (the camera feature is planned, not built yet; when it ships it will be on-device too).
- Your Cloudflare token (encrypted with the Android Keystore).

## What leaves your phone
- The text of what you said to IMO, plus IMO's built-in personality prompt, sent to **Cloudflare Workers AI** to get a reply.
- Nothing else. No audio, images, location, contacts, or daily log.

## Cloudflare
Cloudflare's published Workers AI data-usage page says that standard requests are processed without retaining inputs or outputs, and that content is not used to train models: https://developers.cloudflare.com/workers-ai/platform/data-usage/ . Those are Cloudflare's commitments, not ours. IMO does not use AI Gateway, logging, caching, or storage.

## We collect nothing
The app has no analytics, no ads, and no server of ours.

## Permissions and why
Microphone (listening), camera (planned), overlay (floating face), accessibility (keeps IMO running and shows it over the lock screen; it does not read your screen), notifications (required for the running service), internet (reach Cloudflare).

---
## بالعربي
- الصوت بيفضل على موبايلك. IMO بيستخدم متعرّف الكلام اللي على الجهاز بس. لو موبايلك معندوش، IMO مش بيسمع، ومش بيحوّل لمتعرّف سحابي.
- الذي يخرج من موبايلك: نص كلامك لـ IMO مع شخصيته الجاهزة، لـ Cloudflare Workers AI عشان الرد. مفيش صوت ولا صور ولا موقع ولا جهات اتصال ولا سجل يومي.
- Cloudflare بتقول في صفحتها الرسمية إن الطلبات العادية بتتعالج من غير احتفاظ بالمدخلات والمخرجات، ومبتدربش نماذج على المحتوى (الرابط فوق). دي تعهدات Cloudflare مش تعهداتنا.
- مفيش تحليلات ولا إعلانات ولا سيرفر بتاعنا.
