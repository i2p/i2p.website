---
title: "تكوين متصفح الويب"
description: "تكوين المتصفحات الشائعة لاستخدام بروكسيات HTTP/HTTPS الخاصة بـ I2P على سطح المكتب و Android"
slug: "browser-config"
aliases:
  - "/ar/firefox"
  - "/ar/firefox/"
  - "/ar/htproxyports"
  - "/ar/htproxyports/"
lastUpdated: "2025-10"
accurateFor: "2.10.0"
type: docs
---

يوضح هذا الدليل كيفية تكوين المتصفحات الشائعة لإرسال حركة المرور عبر الوكيل HTTP المدمج في I2P. ويغطي متصفحات Safari وFirefox وChrome/Chromium مع تعليمات مفصلة خطوة بخطوة.

**ملاحظات هامة**:

- وكيل HTTP الافتراضي في I2P يستمع على `127.0.0.1:4444`.
- يحمي I2P حركة المرور داخل شبكة I2P (مواقع .i2p).
- تأكد من أن router الخاص بـ I2P يعمل قبل تكوين متصفحك.

## Safari (macOS)

يستخدم Safari إعدادات الوكيل (proxy) على مستوى النظام في macOS.

### Step 1: Open Network Settings

1. افتح **Safari** وانتقل إلى **Safari ← الإعدادات** (أو **التفضيلات**)
2. انقر على علامة التبويب **متقدم**
3. في قسم **البروكسيات**، انقر على **تغيير الإعدادات...**

سيؤدي هذا إلى فتح إعدادات الشبكة في نظام Mac الخاص بك.

![إعدادات Safari المتقدمة](/images/guides/browser-config/accessi2p_1.png)

### الخطوة 1: فتح إعدادات الشبكة

1. في إعدادات الشبكة، قم بتحديد مربع الاختيار **Web Proxy (HTTP)**
2. أدخل ما يلي:
   - **Web Proxy Server**: `127.0.0.1`
   - **Port**: `4444`
3. انقر على **OK** لحفظ إعداداتك

![تكوين البروكسي في Safari](/images/guides/browser-config/accessi2p_2.png)

يمكنك الآن تصفح مواقع `.i2p` في Safari!

**ملاحظة**: ستؤثر إعدادات الوكيل هذه على جميع التطبيقات التي تستخدم وكلاء نظام macOS. فكر في إنشاء حساب مستخدم منفصل أو استخدام متصفح مختلف حصريًا لـ I2P إذا كنت ترغب في عزل تصفح I2P.

## Firefox (Desktop)

يمتلك Firefox إعدادات البروكسي الخاصة به بشكل مستقل عن النظام، مما يجعله مثاليًا للتصفح المخصص عبر I2P.

### الخطوة 2: تكوين بروكسي HTTP

1. انقر على **زر القائمة** (☰) في أعلى اليمين
2. اختر **الإعدادات**

![إعدادات Firefox](/images/guides/browser-config/accessi2p_3.png)

### Step 2: Find Proxy Settings

1. في مربع البحث بالإعدادات، اكتب **"proxy"**
2. قم بالتمرير إلى **إعدادات الشبكة**
3. انقر على زر **الإعدادات...**

![Firefox Proxy Search](/images/guides/browser-config/accessi2p_4.png)

### الخطوة 1: افتح الإعدادات

1. اختر **إعداد proxy اليدوي**
2. أدخل ما يلي:
   - **HTTP Proxy**: `127.0.0.1`
   - **المنفذ**: `4444`
   - **استخدام هذا proxy لـ HTTPS أيضًا**: `Enable`
3. اترك **SOCKS Host** فارغًا (ما لم تكن بحاجة إلى SOCKS proxy تحديدًا)
4. حدّد **Proxy DNS عند استخدام SOCKS** فقط إذا كنت تستخدم SOCKS proxy
5. انقر على **OK** للحفظ

![إعداد الوكيل اليدوي في Firefox](/images/guides/browser-config/accessi2p_5.png)

يمكنك الآن تصفح مواقع `.i2p` في Firefox!

**نصيحة**: فكر في إنشاء ملف تعريف Firefox منفصل مخصص لتصفح I2P. يحافظ هذا على عزل تصفح I2P الخاص بك عن التصفح العادي. لإنشاء ملف تعريف، اكتب `about:profiles` في شريط عنوان Firefox.

## Chrome / Chromium (Desktop)

متصفحات Chrome والمتصفحات المبنية على Chromium (مثل Brave وEdge وغيرها) تستخدم عادةً إعدادات الوكيل (proxy) الخاصة بالنظام على Windows وmacOS. يوضح هذا الدليل إعداد Windows.

### الخطوة 2: العثور على إعدادات البروكسي

1. انقر على **قائمة النقاط الثلاث** (⋮) في الأعلى على اليمين
2. اختر **الإعدادات**

![إعدادات Chrome](/images/guides/browser-config/accessi2p_6.png)

### الخطوة 3: تكوين البروكسي يدويًا

1. في مربع البحث في الإعدادات، اكتب **"proxy"**
2. انقر على **فتح إعدادات الوكيل (proxy) في جهازك**

![بحث بروكسي Chrome](/images/guides/browser-config/accessi2p_7.png)

### Step 3: Open Manual Proxy Setup

سيؤدي هذا إلى فتح إعدادات الشبكة والإنترنت في Windows.

1. قم بالتمرير لأسفل إلى **إعداد الوكيل يدويًا**
2. انقر على **إعداد**

![إعداد البروكسي في Windows](/images/guides/browser-config/accessi2p_8.png)

### الخطوة 1: افتح إعدادات Chrome

1. قم بتبديل **استخدام خادم بروكسي** إلى **تشغيل**
2. أدخل ما يلي:
   - **عنوان IP للبروكسي**: `127.0.0.1`
   - **المنفذ**: `4444`
3. اختيارياً، أضف استثناءات في **"عدم استخدام خادم البروكسي للعناوين التي تبدأ بـ"** (مثلاً، `localhost;127.*`)
4. انقر على **حفظ**

![إعدادات البروكسي في Chrome](/images/guides/browser-config/accessi2p_9.png)

يمكنك الآن تصفح مواقع `.i2p` في Chrome!

**ملاحظة**: تؤثر هذه الإعدادات على جميع المتصفحات المبنية على Chromium وبعض التطبيقات الأخرى على Windows. لتجنب ذلك، يُفضل استخدام Firefox مع ملف تعريف I2P مخصص بدلاً من ذلك.

### الخطوة 2: افتح إعدادات الوكيل (Proxy)

على نظام Linux، يمكنك تشغيل Chrome/Chromium باستخدام إعدادات البروكسي (proxy flags) لتجنب تغيير إعدادات النظام:

```bash
chromium \
  --proxy-server="http=127.0.0.1:4444 \
  --proxy-bypass-list="<-loopback>"
```
أو قم بإنشاء سكريبت مشغّل لسطح المكتب:

```bash
#!/bin/bash
chromium --proxy-server="http=127.0.0.1:4444" --user-data-dir="$HOME/.config/chromium-i2p"
```
علامة `--user-data-dir` تنشئ ملف تعريف Chrome منفصل لتصفح I2P.

## Firefox (سطح المكتب)

إصدارات Firefox الحديثة "Fenix" تقيد about:config والإضافات افتراضياً. IceRaven هو fork لـ Firefox يُمكّن مجموعة منتقاة من الإضافات، مما يجعل إعداد البروكسي بسيطاً.

التكوين المعتمد على الإضافات (IceRaven):

1) إذا كنت تستخدم IceRaven بالفعل، فكر في مسح سجل التصفح أولاً (القائمة → السجل → حذف السجل). 2) افتح القائمة → الإضافات → مدير الإضافات. 3) ثبّت الإضافة "I2P Proxy for Android and Other Systems". 4) سيقوم المتصفح الآن بالاتصال عبر I2P.

يعمل هذا الامتداد أيضًا على متصفحات Firefox القائمة على ما قبل Fenix إذا تم تثبيته من [AMO](https://addons.mozilla.org/en-US/android/addon/i2p-proxy/).

تفعيل دعم الإضافات الموسع في Firefox Nightly يتطلب عملية منفصلة [موثقة من قبل Mozilla](https://blog.mozilla.org/addons/2020/09/29/expanded-extension-support-in-firefox-for-android-nightly/).

## Internet Explorer / Windows System Proxy

على نظام Windows، يُطبَّق مربع حوار البروكسي الخاص بالنظام على IE ويمكن أن تستخدمه المتصفحات المبنية على Chromium عندما ترث إعدادات النظام.

1) افتح "إعدادات الشبكة والإنترنت" ← "Proxy". 2) فعّل "استخدام خادم proxy لشبكة LAN الخاصة بك". 3) اضبط العنوان `127.0.0.1`، المنفذ `4444` لـ HTTP.. 4) اختياريًا، فعّل "تجاوز خادم proxy للعناوين المحلية".
