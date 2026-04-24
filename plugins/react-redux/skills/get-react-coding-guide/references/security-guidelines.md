# Frontend Security Guidelines (React)

Security in the browser has a different threat model from the backend. The browser runs untrusted code, users can inspect everything, and secrets cannot be hidden. All real security decisions happen server-side — the frontend's job is to not create new vulnerabilities.

---

## 1. XSS (Cross-Site Scripting) Prevention

XSS is the highest-risk frontend vulnerability. An attacker injects malicious script that runs in the victim's browser with full access to cookies, local storage, and the DOM.

### Never use `dangerouslySetInnerHTML` without sanitization

```tsx
// Wrong — raw HTML from any source executes script tags
<div dangerouslySetInnerHTML={{ __html: userContent }} />

// Wrong — even "trusted" server content may have been compromised
<div dangerouslySetInnerHTML={{ __html: article.body }} />

// Correct — sanitize with DOMPurify before rendering
import DOMPurify from 'dompurify';

const SafeHtml = ({ html }: { html: string }) => (
  <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
);

// Correct — restrict allowed tags for rich text editors
const clean = DOMPurify.sanitize(html, {
  ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'ul', 'ol', 'li'],
  ALLOWED_ATTR: ['href', 'target', 'rel'],
});
```

### Sanitize URLs used in `href` and `src`

The `javascript:` URI scheme executes script when a user clicks a link.

```tsx
// Wrong — user-supplied URL can be javascript:alert(1)
<a href={userSuppliedUrl}>Click me</a>

// Correct — validate and sanitize URLs
const isSafeUrl = (url: string): boolean => {
  try {
    const parsed = new URL(url);
    return ['https:', 'http:', 'mailto:'].includes(parsed.protocol);
  } catch {
    return false; // relative URLs — allow or handle separately
  }
};

const SafeLink = ({ href, children }: { href: string; children: React.ReactNode }) => {
  if (!isSafeUrl(href)) return <span>{children}</span>; // degrade gracefully
  return (
    <a href={href} rel="noopener noreferrer" target="_blank">
      {children}
    </a>
  );
};
```

### Never use `eval()`, `new Function()`, or `setTimeout(string)`

```typescript
// All of these execute arbitrary strings as code — never use with user input
eval(userInput);
new Function(userInput)();
setTimeout(userInput, 0);
```

### React's default XSS protection

React automatically escapes values rendered via JSX (`{userText}` is safe). `dangerouslySetInnerHTML` is the only way to bypass this — treat it as a security boundary.

---

## 2. Sensitive Data — Never in the Browser's Persistent Storage

The browser is a public machine from a secrets perspective. Anything in `localStorage`, `sessionStorage`, or non-HttpOnly cookies is readable by any JavaScript on the page — including third-party scripts.

```typescript
// Wrong — attacker with XSS reads this immediately
localStorage.setItem('authToken', token);
sessionStorage.setItem('authToken', token);

// Correct — auth tokens live in HttpOnly, Secure, SameSite=Strict cookies
// Set by the server: Set-Cookie: token=...; HttpOnly; Secure; SameSite=Strict; Path=/
// Frontend never touches the token — the browser sends it automatically
```

**What is safe in localStorage / sessionStorage:**
- User preferences (theme, language)
- Non-sensitive UI state
- Cached public data (can be invalidated)

**Never store in localStorage / sessionStorage:**
- Auth tokens (JWT, session tokens, refresh tokens)
- API keys
- PII (SSN, credit card numbers, health data)
- Password or any credential

### Clear sensitive Redux state on logout

```typescript
// authSlice.ts — clear everything on logout
export const authSlice = createSlice({
  name: 'auth',
  initialState,
  reducers: {
    logout: () => initialState, // wipe the entire slice
  },
});

// In the root reducer — reset ALL state on logout
const rootReducer = (state: RootState | undefined, action: AnyAction) => {
  if (action.type === logout.type) {
    state = undefined; // forces all slices to use initialState
  }
  return combinedReducer(state, action);
};
```

---

## 3. Environment Variables Are Not Secrets

Variables prefixed with `VITE_` or `REACT_APP_` are bundled into the JavaScript that ships to the browser. Anyone can see them in the browser DevTools or by downloading the JS bundle.

```bash
# Wrong — these are public, not secrets
VITE_STRIPE_SECRET_KEY=sk_live_...    # visible to all users
REACT_APP_DB_PASSWORD=supersecret     # visible to all users

# OK — public identifiers (publishable, not secret)
VITE_STRIPE_PUBLIC_KEY=pk_live_...    # publishable key — safe
VITE_API_BASE_URL=https://api.example.com
VITE_APP_VERSION=1.0.0
```

**Real secrets** (API keys, DB passwords) must stay on the server. The frontend calls your backend; your backend calls the third-party service using the real secret.

---

## 4. `target="_blank"` — Always Add `rel="noopener noreferrer"`

Without this, the opened page can access `window.opener` and redirect the parent tab (tabnapping attack).

```tsx
// Wrong
<a href={url} target="_blank">Open</a>

// Correct
<a href={url} target="_blank" rel="noopener noreferrer">Open</a>
```

---

## 5. Open Redirect Prevention

Never redirect to a URL controlled entirely by the user without validation.

```typescript
// Wrong — attacker crafts /redirect?to=https://evil.com and user trusts your domain
const { to } = useSearchParams();
navigate(to); // or window.location.href = to

// Correct — allowlist of safe targets
const SAFE_REDIRECT_PATHS = ['/dashboard', '/profile', '/settings'];

const safeRedirect = (to: string | null, fallback = '/dashboard') => {
  if (!to) return fallback;
  // Only allow relative paths on the same origin
  if (to.startsWith('/') && !to.startsWith('//') && SAFE_REDIRECT_PATHS.some(p => to.startsWith(p))) {
    return to;
  }
  return fallback;
};

navigate(safeRedirect(searchParams.get('redirect')));
```

---

## 6. Content Security Policy (CSP)

CSP is a browser-enforced allowlist of where scripts, styles, images, and other resources can load from. It is the most effective XSS mitigation layer. Set it via HTTP headers from the server (or `<meta>` as a fallback).

```
# Server-side HTTP header (preferred)
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-{RANDOM_NONCE}';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https:;
  connect-src 'self' https://api.yourapp.com;
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';
```

```tsx
// React: avoid inline styles that need 'unsafe-inline' in CSP
// Wrong — requires 'unsafe-inline' style-src
<div style={{ color: dynamicColor }}>...</div>

// Better — use CSS classes, CSS variables, or css-in-js with nonces
```

---

## 7. CSRF — Frontend Side

CSRF is primarily a server-side protection, but the frontend must cooperate.

```typescript
// If using cookie-based auth, include CSRF token from meta tag or cookie on mutating requests
const getCsrfToken = (): string =>
  document.querySelector<HTMLMetaElement>('meta[name="csrf-token"]')?.content ?? '';

const apiClient = axios.create({ baseURL: '/api' });
apiClient.interceptors.request.use(config => {
  if (['post', 'put', 'patch', 'delete'].includes(config.method ?? '')) {
    config.headers['X-CSRF-Token'] = getCsrfToken();
  }
  return config;
});

// If using SameSite=Strict cookies + HTTPS, CSRF tokens may be optional
// (but check server requirements)
```

---

## 8. Input Validation (UX, not Security)

Client-side validation is **UX only** — it is never the security boundary. Attackers bypass the browser entirely.

```tsx
// Client-side validation — provides fast feedback, not security
const validateEmail = (email: string): string | null =>
  /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email) ? null : 'Invalid email format';

// The server MUST re-validate everything — always
```

---

## 9. File Upload Security

```tsx
// Wrong — accept any file type
<input type="file" onChange={handleUpload} />

// Correct — restrict MIME types and size client-side (server must still validate)
const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp', 'application/pdf'];
const MAX_SIZE_BYTES = 5 * 1024 * 1024; // 5 MB

const handleFileChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  const file = e.target.files?.[0];
  if (!file) return;

  if (!ALLOWED_TYPES.includes(file.type)) {
    setError('Only JPEG, PNG, WebP, and PDF files are allowed.');
    return;
  }
  if (file.size > MAX_SIZE_BYTES) {
    setError('File must be smaller than 5 MB.');
    return;
  }
  uploadFile(file);
};

<input type="file" accept="image/jpeg,image/png,image/webp,application/pdf" onChange={handleFileChange} />
```

---

## 10. Dependency Security

Third-party packages are a significant attack vector (supply chain attacks).

```bash
# Audit for known vulnerabilities — run in CI
npm audit
npm audit --audit-level=high  # fail CI on high/critical

# Fix automatically where possible
npm audit fix

# Check outdated packages
npm outdated

# Use package-lock.json (npm) or yarn.lock — always commit lock files
# Lock files pin exact transitive dependency versions
```

- Avoid packages with few maintainers, no recent releases, or very few downloads
- Prefer well-known packages from large organizations
- Enable Dependabot / Renovate to auto-open PRs for security patches

---

## 11. Subresource Integrity (SRI)

If loading scripts or styles from a CDN, add `integrity` and `crossorigin` attributes.

```html
<!-- Without SRI — CDN compromise injects malicious script -->
<script src="https://cdn.example.com/lib.js"></script>

<!-- With SRI — browser refuses to execute if hash doesn't match -->
<script
  src="https://cdn.example.com/lib.js"
  integrity="sha384-abc123..."
  crossorigin="anonymous"
></script>
```

---

## 12. Prototype Pollution Prevention

```typescript
// Wrong — merging untrusted objects can pollute Object.prototype
const config = { ...defaultConfig, ...JSON.parse(userInput) };

// Correct — validate structure before merging
const userConfig = JSON.parse(userInput);
if (typeof userConfig !== 'object' || userConfig === null || Array.isArray(userConfig)) {
  throw new Error('Invalid config format');
}
// Use explicit key allowlist
const safeConfig = {
  theme: typeof userConfig.theme === 'string' ? userConfig.theme : defaultConfig.theme,
  language: typeof userConfig.language === 'string' ? userConfig.language : defaultConfig.language,
};
```

---

## 13. Security Headers (Configured Server-Side, Enforced Browser-Side)

These must be set by the web server or CDN — not by React. But frontend devs must know they are required.

| Header | Value | Protects Against |
|---|---|---|
| `Content-Security-Policy` | See §6 | XSS |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Protocol downgrade, MITM |
| `X-Content-Type-Options` | `nosniff` | MIME sniffing |
| `X-Frame-Options` | `DENY` or `SAMEORIGIN` | Clickjacking |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Info leakage |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Feature abuse |

---

## OWASP Top 10 — Frontend Mapping

| OWASP | Frontend concern |
|---|---|
| A01 Broken Access Control | Never hide-only security — enforce on server; verify permissions before rendering sensitive UI |
| A02 Cryptographic Failures | HTTPS everywhere; no secrets client-side; HttpOnly cookies |
| A03 Injection | XSS prevention (§1); sanitize before `dangerouslySetInnerHTML` |
| A05 Security Misconfiguration | CSP headers; `rel="noopener noreferrer"`; no `*` CORS origins |
| A06 Vulnerable Components | `npm audit`; lock files; Dependabot |
| A07 Auth Failures | Tokens in HttpOnly cookies; clear state on logout |
| A08 Software Integrity | SRI for CDN assets; lock files |
