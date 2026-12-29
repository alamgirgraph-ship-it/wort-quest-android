WORT QUEST — ANDROID APK BUILD

আপনার অ্যাপটি মূলত HTML/CSS/JavaScript-ভিত্তিক একটি Progressive Web App (PWA)।
এই প্যাকেজে মূল অ্যাপের ফাইল www/ ফোল্ডারে অপরিবর্তিত রাখা হয়েছে এবং Capacitor + GitHub Actions দিয়ে APK তৈরির ব্যবস্থা যোগ করা হয়েছে।

ফোন দিয়ে APK বানানোর ধাপ:
1. GitHub.com-এ অ্যাকাউন্টে লগইন করুন।
2. New repository তৈরি করুন; নাম দিন wort-quest-android। Public বা Private যেকোনোটি চলবে।
3. এই ZIP Extract করে ভেতরের সব ফাইল ও .github ফোল্ডারসহ repository-তে upload করুন। Root-এ package.json, capacitor.config.json, www/ এবং .github/ থাকবে।
4. GitHub repository-তে Actions tab খুলুন।
5. “Build Wort Quest APK” workflow নির্বাচন করুন।
6. “Run workflow” চাপুন। Build শেষ হওয়া পর্যন্ত অপেক্ষা করুন।
7. সফল হলে Actions-এর ওই run-এর নিচে Artifacts থেকে “Wort-Quest-debug-APK” ডাউনলোড করুন।
8. ZIP extract করে app-debug.apk ফোনে ইনস্টল করুন। Android চাইলে unknown apps install করার অনুমতি দিতে হবে।

গুরুত্বপূর্ণ:
- এটি debug APK; নিজের ফোনে পরীক্ষা/ইনস্টলের জন্য। Play Store release-এর জন্য আলাদা signed release build প্রয়োজন।
- GitHub Actions-এর public repository-তে সাধারণত free minutes পাওয়া যায়; private repo-তে account-এর quota/limits প্রযোজ্য হতে পারে।
- Build ব্যর্থ হলে Actions-এর error log পাঠান; error অনুযায়ী ঠিক করতে হবে।
- অ্যাপের শব্দের ডেটা words.json-এ আছে; UI index.html-এ।
