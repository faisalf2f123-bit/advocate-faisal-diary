ADVOCATE FAISAL DIARY - Firebase Hosting Package

এই প্যাকেজটি Firebase project advocate-faisal-diary-এর Hosting-এ প্রকাশের জন্য প্রস্তুত।
এতে আগের Firebase Authentication, Cloud Firestore এবং Reference collection-এর config রাখা হয়েছে।
কোনো Firestore data বা Security Rules পরিবর্তন করা হয়নি।

প্রকাশের জন্য প্রয়োজন:
- Node.js ইনস্টল করা কম্পিউটার
- যে Google account-এ Firebase project-এর access আছে

ধাপ:
1. ZIP Extract করুন।
2. Extract করা ADVOCATE_FAISAL_DIARY_FIREBASE_HOSTING ফোল্ডারটি কম্পিউটারে খুলুন।
3. ওই ফোল্ডারের ভেতরে Terminal / Command Prompt খুলুন।
4. নিচের কমান্ডগুলো একে একে চালান:

   npm install -g firebase-tools
   firebase login
   firebase deploy --only hosting

5. সফল হলে Firebase Hosting একটি URL দেখাবে। সাধারণত:
   https://advocate-faisal-diary.web.app

গুরুত্বপূর্ণ:
- firebase deploy কমান্ডে অবশ্যই --only hosting ব্যবহার করবেন।
- এতে শুধু ওয়েবসাইটের ফাইল Hosting-এ যাবে। Firestore Rules, Authentication বা database deploy হবে না।
- বর্তমান Netlify site মুছে যাবে না।
- Firebase Hosting URL তৈরি/চালু হওয়ার পর Firebase Authentication-এর Authorized domains-এ
  advocate-faisal-diary.web.app এবং advocate-faisal-diary.firebaseapp.com না থাকলে যোগ করতে হবে।
- Firebase Hosting চালু না হওয়া পর্যন্ত পুরোনো Netlify site ব্যবহার করতে পারবেন।

ফোন থেকে শুধু ZIP আপলোড করে সরাসরি Firebase Hosting deploy করা যায় না; প্রথম deploy-এর জন্য
Firebase CLI চালানোর পরিবেশ দরকার। কম্পিউটার না থাকলে পরের ধাপে browser-based বিকল্প সেটআপ করব.
