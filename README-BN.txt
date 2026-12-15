AVX PREMIUM Android APK project

এই প্রজেক্টটি আপনার দেওয়া AVX PREMIUM HTML-কে Android WebView অ্যাপে প্যাকেজ করে।
ডেটা ফোনের অ্যাপের ভেতরে localStorage-এ থাকবে। অ্যাপ ডেটা clear/uninstall করলে ডেটা মুছে যেতে পারে।

APK বানানোর সহজ উপায় (GitHub Actions):
1. GitHub-এ নতুন একটি repository তৈরি করুন।
2. এই ZIP-এর ভেতরের সব ফাইল repository-তে upload করুন (root-এ settings.gradle, build.gradle, app folder এবং .github folder থাকবে)।
3. Actions tab খুলুন। প্রথমবার workflow enable করতে বললে enable করুন।
4. “Build AVX PREMIUM APK” workflow নির্বাচন করে Run workflow চাপুন।
5. Build শেষ হলে নিচে Artifacts থেকে “AVX-PREMIUM-APK” download করুন। ZIP-এর মধ্যে app-debug.apk থাকবে।
6. APK ফোনে install করার সময় Android-এর অনুমতি চাইলে অনুমতি দিন।

Package: com.avx.premium
Version: 1.0 (debug build)

নোট: এটি debug APK; Play Store প্রকাশের জন্য signed release build আলাদাভাবে করতে হবে।
