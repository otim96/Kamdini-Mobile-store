KAMDINI MOBILE STORE - ANDROID APK BUILD PROJECT

This is an Android WebView app project containing the store catalogue and WhatsApp checkout.
The APK is NOT compiled or signed for Play Store release yet.

BUILD APK USING GITHUB ACTIONS (can be done from your phone):
1. Sign in to GitHub and create a new repository.
2. Upload all files and folders in this project to the repository (keep the .github folder).
3. Open the repository's Actions tab.
4. Select 'Build Kamdini Mobile Store APK' and tap 'Run workflow'.
5. When the workflow completes successfully, open that run and download the artifact named
   'Kamdini-Mobile-Store-debug-apk'.
6. Extract the downloaded ZIP and install app-debug.apk on your Android phone.
   Android may ask you to allow installation from that browser/file manager.

APP FEATURES:
- Product catalogue: phones, clothes, shoes, accessories
- Search and category filters
- UGX prices and shopping cart
- Guest checkout by WhatsApp to 0784728300
- Store manager PIN in starter storefront: 2468

IMPORTANT LIMITATIONS:
- Product manager changes and cart data are stored locally on each device.
- This is a starter app; it does not yet have shared cloud inventory, online payment,
  customer order dashboard, or secure administrator login.
- Debug APK is for testing. A release APK for public distribution/Play Store needs a
  proper signing key, privacy policy, testing, and final configuration.
