# ConnectX — Chat & UID Checker starter

## কী আছে
- Google sign-in (Firebase Authentication)
- Username দিয়ে ইউজার খোঁজা
- Firestore-এ one-to-one live chat
- Profile display name ও username
- UID checker-এর UI placeholder (আসল game API সংযুক্ত নয়)

## Firebase সেটআপ
1. https://console.firebase.google.com/ এ একটি project তৈরি করুন।
2. Authentication → Sign-in method → Google enable করুন।
3. Firestore Database তৈরি করুন।
4. Project settings → Your apps → Web app তৈরি করে Firebase config কপি করুন।
5. `index.html`-এর `firebaseConfig`-এ নিজের config বসান।
6. Authentication → Settings → Authorized domains-এ আপনার GitHub Pages domain যোগ করুন।
7. Firestore → Rules-এ `firestore.rules` ফাইলের নিয়মগুলো publish করুন।

## GitHub Pages
1. GitHub-এ একটি public repository তৈরি করুন।
2. `index.html` এবং `firestore.rules` আপলোড করুন।
3. Settings → Pages → Deploy from a branch → `main` এবং `/root` নির্বাচন করুন।
4. Save করুন। GitHub Pages URL-টি Firebase Authorized domains-এ যোগ করুন।

## গুরুত্বপূর্ণ
- এটি একটি starter/demo। বাস্তব ব্যবহারের আগে Firestore rules, username uniqueness, spam/rate limits, reporting/blocking, privacy policy এবং moderation আরও শক্ত করতে হবে।
- Firebase web config ব্রাউজারে দেখা যায়; এটি স্বাভাবিক। নিরাপত্তা Firestore Rules ও Authentication দিয়ে করতে হবে।
- Gmail পাসওয়ার্ড কখনো নিজের ওয়েবসাইটে চাইবেন না; Google sign-in popup ব্যবহার করুন।
- UID Checker এখনো আসল গেম API-তে যুক্ত নয়। কেবল গেমের অনুমোদিত API ব্যবহার করুন।
- ছবি আপলোড, voice/video call, read receipts, typing indicator, push notifications এখনো অন্তর্ভুক্ত নয়।
