# Designer Android APK (Fresh Build v1.1.0)

## GitHub Actions দিয়ে নতুন APK বানানোর নিয়ম
1. GitHub-এ নতুন একটি রিপো তৈরি করুন (অথবা পুরনো `DesignerAPK` রিপোর ফাইলগুলো মুছে এই জিপের সব ফাইল আপলোড করুন)।
2. `.github/workflows/build-apk.yml` ফাইলটি যেন ঠিক জায়গায় থাকে তা নিশ্চিত করুন।
3. **Actions** ট্যাবে গিয়ে **`Build Designer Android APK`** → **Run workflow** চাপুন।
4. সবুজ টিক (`✓`) এলে **Artifacts** থেকে **`Designer-APK`** ডাউনলোড ও আনজিপ করে **`Designer.apk`** ফোনে ইন্সটল করুন।

## এই নতুন ভার্সনে যা যা ফিক্স করা হয়েছে
- আপনার নতুন গোলাপি-কালো লোগো (`mdpi` থেকে `xxxhdpi` এবং Android 8+ Adaptive Icon) যুক্ত করা হয়েছে।
- `gradle.properties`-এ `android.useAndroidX=true` যুক্ত করা হয়েছে যাতে GitHub Actions বিল্ড কোনোভাবেই ফেইল না করে।
- WebView সাদা স্ক্রিন ফিক্স (`LAYER_TYPE_NONE`, অটো ক্যাশ ক্লিয়ার, `onRenderProcessGone` রিকভারি, বাংলা এরর মেসেজ ও **"আবার চেষ্টা করুন"** বাটন)।
- ছবি, ভিডিও ও অডিও আপলোডের জন্য মাল্টি-ফাইল চুজার এবং ক্যামেরা/মাইক্রোফোন পারমিশন।
