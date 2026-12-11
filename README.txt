ADVOCATE FAISAL DIARY
=====================

Files:
- index.html: Firebase-connected web app.
- advocate-faisal-diary-icon-512.png: app icon (included when available).

Deployment:
1. Extract the ZIP.
2. Upload index.html and the PNG icon together to your hosting provider.
3. Keep the Firebase project configuration unchanged.
4. Test Admin and Mohori accounts separately before entering live case data.

Security:
Firestore Security Rules, not just the browser interface, must enforce role access.
Confirm that Mohori users can read only assigned cases and cannot directly change
case dates or edit other case fields. Date changes should pass through Admin approval.
The PIN stored in a browser is not a substitute for server-side authorization.

This package is based on the latest HTML source available in the project files.
