# Life Energy Calculator

"Your Money or Your Life" (Vicki Robin) বইয়ের Life Energy কনসেপ্টের উপর ভিত্তি করে বানানো একটি স্ট্যাটিক, single-page টুল। কোনো বিল্ড স্টেপ বা ব্যাকএন্ড লাগে না — শুধু একটা `index.html` ফাইল, যেটা যেকোনো স্ট্যাটিক হোস্টে সরাসরি ডিপ্লয় করা যায়।

## ফাইল

- `index.html` — পুরো অ্যাপ (HTML + CSS + JS একসাথে)
- `vercel.json` — Vercel-এর জন্য ছোট্ট কনফিগ (clean URLs)

## GitHub-এ আপলোড

```bash
git init
git add .
git commit -m "Life Energy Calculator"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

(অথবা GitHub ওয়েবসাইট থেকে "Create new repository" → "Upload files" দিয়ে সরাসরি `index.html` ও `vercel.json` টেনে দিন।)

## Vercel-এ ডিপ্লয়

1. [vercel.com](https://vercel.com) -এ লগইন করুন (GitHub অ্যাকাউন্ট দিয়ে করলে সবচেয়ে সহজ)।
2. **Add New → Project** ক্লিক করুন।
3. আপনার উপরের GitHub রিপোজিটরিটা **Import** করুন।
4. Framework Preset-এ **"Other"** (বা স্বয়ংক্রিয়ভাবে detect হবে) থাকবে — Build Command এবং Output Directory খালি রাখুন, কিছু পরিবর্তনের দরকার নেই।
5. **Deploy** চাপুন।

কয়েক সেকেন্ডের মধ্যে একটা লাইভ URL (যেমন `your-project.vercel.app`) পেয়ে যাবেন। এরপর GitHub রিপোতে যেকোনো পরিবর্তন push করলেই Vercel স্বয়ংক্রিয়ভাবে নতুন ভার্সন ডিপ্লয় করে দেবে।

## নোট

- ব্যবহারকারীর ইনপুট (আয়, খরচ, ইত্যাদি) ব্রাউজারের `localStorage`-এ সংরক্ষিত হয় — তাই পেজ রিলোড করলেও আগের ডেটা থেকে যাবে। এটা প্রতিটি ব্রাউজার/ডিভাইসে আলাদাভাবে সংরক্ষিত হয় (কোনো সার্ভার বা ডাটাবেজ ছাড়াই), তাই ব্যবহারকারীর প্রাইভেসি সুরক্ষিত থাকে।
- সম্পূর্ণ স্ট্যাটিক ফাইল হওয়ায় কোনো এনভায়রনমেন্ট ভ্যারিয়েবল, API কী, বা ব্যাকএন্ড সেটআপ লাগে না।

