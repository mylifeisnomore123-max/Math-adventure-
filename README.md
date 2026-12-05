# গণিত অ্যাডভেঞ্চার – সেটআপ গাইড

অ্যাডমিন ইমেইল: mylifeisnomore123@gmail.com (`firestore.rules` ও `index.html` এ সেট করা আছে)

## ১. Firebase
1. https://console.firebase.google.com → **Add project** (Analytics বন্ধ রাখলেও চলবে)।
2. **Build → Authentication → Get started → Google** চালু করুন (Support email দিন)।
3. **Build → Firestore Database → Create database** (production mode, নিকটতম region)।
4. **Project settings → Your apps → Web (</>)** → অ্যাপ রেজিস্টার করে `firebaseConfig` কপি করুন।
5. `firebase-config.js` ফাইলে সেই মানগুলো বসান।
6. `.firebaserc` এবং `.github/workflows/deploy.yml` এ `project-d394265b-84d6-4331-84c` বদলে আপনার Project ID দিন।

## ২. কম্পিউটারে ডিপ্লয় (Node.js লাগবে)
```
npm i -g firebase-tools
firebase login
firebase deploy --only hosting,firestore:rules
```
শেষে `https://project-d394265b-84d6-4331-84c.web.app` লিংকে গেম চালু হবে।

## ৩. GitHub
```
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/math-adventure.git
git push -u origin main
```
অটো-ডিপ্লয় (push করলেই আপডেট) চালু করতে সবচেয়ে সহজ: `firebase init hosting:github` চালান, এটি নিজেই `FIREBASE_SERVICE_ACCOUNT` সিক্রেট বানিয়ে দেয়। (বদলে চাইলে সিক্রেটটি GitHub → Settings → Secrets এ নিজে যোগ করুন।)

## ৪. ফোনে অ্যাপ
Chrome এ লিংক খুলে ⋮ → **Add to Home screen / Install app**। iPhone এ Safari → Share → **Add to Home Screen**।
আসল APK লাগলে https://www.pwabuilder.com এ আপনার `.web.app` লিংক দিন।

## ৫. অ্যাডমিন
Google লগইন করে ওই ইমেইল দিয়ে ঢুকলে হোম স্ক্রিনে **⚙️ অ্যাডমিন** বাটন আসবে: প্রশ্ন যোগ/মোছা, খেলোয়াড়ের স্কোর দেখা ও রিসেট।
সত্যিকারের নিরাপত্তা `firestore.rules` থেকে আসে, তাই অন্য কেউ অ্যাডমিন হতে পারবে না।
