# Stripe Auth Telegram Bot - Railway Deployment

## الملفات:
| الملف | الوصف |
|-------|-------|
| `bot.py` | البوت الرئيسي (4 بوابات + Round Robin) |
| `requirements.txt` | المكتبات المطلوبة |
| `Procfile` | أمر التشغيل لـ Railway |
| `runtime.txt` | نسخة Python |
| `nixpacks.toml` | إعدادات البناء |
| `railway.json` | إعدادات Railway |

## طريقة الرفع على Railway:

### الطريقة 1: عبر GitHub (مُوصى بها)
1. أنشئ Repository جديد على GitHub
2. ارفع كل الملفات الموجودة في هذا المجلد
3. ادخل https://railway.com
4. اضغط **New Project**
5. اختر **Deploy from GitHub repo**
6. اختر الـ Repository
7. Railway سيبني ويشغل البوت تلقائياً

### الطريقة 2: عبر Railway CLI
```bash
npm install -g @railway/cli
railway login
railway init
railway up
```

## ملاحظات مهمة:
- البوت يعمل كـ **Worker** وليس Web Service (لا يحتاج PORT)
- إذا Railway طلب PORT، تجاهله - البوت يعمل بدون port
- التوكن وايدي المالك موجودين داخل bot.py
- البوت يعيد التشغيل تلقائياً عند أي خطأ (restartPolicyType: ON_FAILURE)
