# Pre-Deployment Checklist

Before deploying to production, verify the following:

## 1. Environment Variables
- [ ] `NEXT_PUBLIC_ADMIN_EMAIL` is set correctly.
- [ ] Firebase configuration API keys are correct.
- [ ] `OPENROUTER_API_KEY` is valid (for AI chat).

## 2. Firebase Configuration
- [ ] **Authorized Domains**: Added your production domain (e.g., `vercel.app` or custom domain) to Firebase Authentication settings.
- [ ] **Firestore Indexes**: Ensure any required composite indexes are built (check Firebase Console for link if specific queries fail).
- [ ] **Firestore Rules**: Copied content of `firestore.rules` to Firebase Console -> Firestore -> Rules.

## 3. Functionality Check
- [ ] **Admin Access**: Verify you can access `/admin` (via the gear icon) and that the "Save" buttons work.
- [ ] **Bundle Initialization**: Verify "Complete Digital Systems" section loads on the homepage.
- [ ] **Cart**: Verify adding bundles and services to cart works.
- [ ] **AI Chat**: Verify the chatbot responds and uses the correct model.
- [ ] **Pricing**: Check that regional pricing (IN/GLOBAL) toggles correctly based on region selection.

## 4. Performance & polish
- [ ] **Linting**: Run `npm run lint` to catch potential build errors.
- [ ] **Build Test**: Run `npm run build` locally to ensure no build-time errors occur.
