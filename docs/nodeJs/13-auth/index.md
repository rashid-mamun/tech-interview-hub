---
sidebar_position: 1
title: 'Authentication and Authorization'
---

## 57. What is the difference between authentication and authorization?

- **Authentication (প্রমাণীকরণ):** আপনি কে? — এটি User-এর Identity verify করে (যেমন: Login করা, Password বা Token চেক করা)।
- **Authorization (অনুমতি):** আপনি কী করতে পারবেন? — এটি User-এর Permission/Role চেক করে (যেমন: Admin vs Regular User)।

**উদাহরণ:**
```javascript
// Authentication — JWT Token verify করে user খোঁজা
async function authenticate(req, res, next) {
    const token = req.headers.authorization?.split(' ')[1];
    if (!token) return res.status(401).json({ error: 'Unauthenticated' });
    try {
        req.user = jwt.verify(token, process.env.JWT_SECRET, { algorithms: ['HS256'] });
    } catch {
        return res.status(401).json({ error: 'Invalid token' });
    }
    next();
}

// Authorization — User role check করা
function authorize(...roles) {
    return (req, res, next) => {
        if (!roles.includes(req.user.role)) {
            return res.status(403).json({ error: 'Forbidden' });
        }
        next();
    };
}

// Use case: শুধু Admin-ই delete করতে পারবে
router.delete('/users/:id', authenticate, authorize('admin'), deleteUser);
```

### What is the difference between session-based auth and token-based auth?
| বৈশিষ্ট্য | Session-based Auth | Token-based Auth (JWT) |
|---|---|---|
| **State** | Server-এ session data (stateful) store থাকে। | সম্পূর্ণ Stateless, Token-এর ভেতরেই সব তথ্য থাকে। |
| **Revocation** | Server থেকে Session delete করলেই কাজ শেষ। | Token expire হওয়ার আগ পর্যন্ত revoke করা কঠিন। |
| **Scale** | Sticky session বা Redis (Shared Store) দরকার হয়। | যেকোনো server independently validate করতে পারে। |
| **Best For** | Traditional Server-rendered Web app | SPA (React/Vue), Mobile App, Microservices |

---

## 58. How do you implement JWT authentication in Node.js?

JWT (JSON Web Token) হলো একটি secure token format যা API authentication-এর জন্য সর্বাধিক ব্যবহৃত হয়।

**Implementation Example:**
```javascript
const jwt = require('jsonwebtoken');

// Token তৈরি (Sign) - Login করার সময়
const accessToken = jwt.sign(
    { userId: user.id, role: user.role },
    process.env.JWT_SECRET,
    { expiresIn: '15m', algorithm: 'HS256' } // 15 মিনিট পর expire হবে
);

// Token যাচাই (Verify) - Protected route-এর জন্য Middleware
function verifyJWT(req, res, next) {
    try {
        const token = req.headers.authorization?.replace('Bearer ', '');
        if (!token) return res.status(401).json({ error: 'No token provided' });
        
        const decoded = jwt.verify(token, process.env.JWT_SECRET, { algorithms: ['HS256'] });
        req.user = decoded;
        next();
    } catch (err) {
        const code = err.name === 'TokenExpiredError' ? 'TOKEN_EXPIRED' : 'TOKEN_INVALID';
        res.status(401).json({ error: code });
    }
}
```

### What is the difference between `jwt.sign` with a secret vs an RSA private key?
- **HS256 (Symmetric):** একটিমাত্র `secret` key দিয়ে Token Sign এবং Verify করা হয়। এটি Single Server architecture-এর জন্য ভালো।
- **RS256 (Asymmetric/RSA):** **Private Key** দিয়ে Sign করা হয়, এবং **Public Key** দিয়ে Verify করা হয়। এটি Microservices-এর জন্য Best Practice, কারণ Service B শুধু Public Key দিয়ে token verify করতে পারবে, কিন্তু নতুন token তৈরি (Sign) করতে পারবে না।

---

## 59. What is OAuth 2.0 and how do you implement it in Node.js?

OAuth 2.0 হলো একটি authorization framework যা ইউজারদের তাদের পাসওয়ার্ড না দিয়েই কোনো থার্ড-পার্টি অ্যাপ্লিকেশনকে তাদের ডেটা অ্যাক্সেস করার অনুমতি দেয় (যেমন: "Login with Google")।

**কিভাবে কাজ করে (Authorization Code Flow):**
1. User-কে Google-এর login page-এ redirect করা হয়।
2. Login সফল হলে Google একটি `code` সহ আমাদের redirect URI-তে পাঠায়।
3. Backend সেই `code`-টি Google-এর কাছে পাঠিয়ে `access_token` বা `id_token` নিয়ে আসে।

> **Security Note:** Production-এ redirect করার সময় একটি random `state` parameter পাঠানো এবং callback-এ সেটা যাচাই করা উচিত — এটি CSRF attack প্রতিরোধ করে। নিচের উদাহরণে simplicity-র জন্য সেটা বাদ দেওয়া হয়েছে।

**Implementation (without Passport):**
```javascript
app.get('/auth/callback', async (req, res) => {
    const { code } = req.query;
    
    // Code দিয়ে Token exchange করা
    const tokenResponse = await fetch('https://oauth2.googleapis.com/token', {
        method: 'POST',
        body: new URLSearchParams({
            client_id: process.env.GOOGLE_CLIENT_ID,
            client_secret: process.env.GOOGLE_CLIENT_SECRET,
            code,
            redirect_uri: 'http://localhost:3000/auth/callback',
            grant_type: 'authorization_code',
        })
    });
    
    const { access_token, id_token } = await tokenResponse.json();
    const user = jwt.decode(id_token); // Google থেকে User info পেলাম
    
    // Database-এ save করে নিজেদের App-এর JWT তৈরি
    const appToken = jwt.sign({ userId: user.sub }, process.env.JWT_SECRET);
    res.json({ token: appToken });
});
```

---

## 60. What is Passport.js and how does it work?

Passport.js হলো Node.js-এর সবচেয়ে জনপ্রিয় authentication middleware। এটি বিভিন্ন "Strategies"-এর মাধ্যমে authentication process-কে modular এবং সহজ করে। (যেমন: Local Strategy, JWT Strategy, Google Strategy)।

**কীভাবে কাজ করে:**
```javascript
const passport = require('passport');
const { Strategy: LocalStrategy } = require('passport-local');

// ১. Strategy define করা
passport.use(new LocalStrategy(
    { usernameField: 'email' },
    async (email, password, done) => {
        try {
            const user = await User.findOne({ email });
            // Password verification (`bcrypt` ব্যবহার করে)
            if (!user || !await bcrypt.compare(password, user.password)) {
                return done(null, false, { message: 'Invalid credentials' });
            }
            return done(null, user); // Success
        } catch (err) {
            return done(err);
        }
    }
));

// ২. Route-এ Middleware হিসেবে ব্যবহার করা
app.post('/login', passport.authenticate('local', { session: false }), (req, res) => {
    // passport req.user-এ verified user-কে দিয়ে দেয়
    const token = jwt.sign({ userId: req.user.id }, process.env.JWT_SECRET);
    res.json({ token });
});
```

---

## 61. How do you implement refresh token rotation in Node.js?

JWT Access Token-এর মেয়াদ সাধারণত কম (যেমন 15 মিনিট) থাকে security-র জন্য। Refresh Token-এর মেয়াদ বেশি (যেমন 7-30 দিন) থাকে, যা দিয়ে নতুন Access Token নেওয়া যায়। **Refresh Token Rotation** মানে হলো, যখনই Refresh Token ব্যবহার করা হবে, তখন আগেরটিকে revoke করে সম্পূর্ণ নতুন একটি Refresh Token ইউজারকে দেওয়া। এটি security অনেক বাড়িয়ে দেয়।

**Implementation Flow:**
```javascript
async function refreshTokens(req, res) {
    const rawToken = req.cookies.refreshToken;
    if (!rawToken) return res.status(401).json({ error: 'No refresh token' });

    // Token-এর SHA-256 hash দিয়ে database থেকে find করা (client-এর পাঠানো userId-এর উপর নির্ভর না করে)
    const tokenHash = crypto.createHash('sha256').update(rawToken).digest('hex');
    const stored = await RefreshToken.findOne({ tokenHash });

    if (!stored || stored.expiresAt <= new Date()) {
        return res.status(401).json({ error: 'Invalid refresh token' });
    }

    if (stored.used) {
        // Warning: Token Reuse Detected! (আগেই ব্যবহার হওয়া token আবার এসেছে)
        await RefreshToken.deleteMany({ userId: stored.userId });
        return res.status(401).json({ error: 'Refresh token reuse detected. Login again.' });
    }

    // Rotation: পুরানো token used mark করা এবং নতুন তৈরি
    stored.used = true;
    await stored.save();
    
    const newAccessToken = jwt.sign({ userId: stored.userId }, process.env.JWT_SECRET, { expiresIn: '15m' });
    const newRefreshToken = crypto.randomBytes(64).toString('hex'); // Opaque String

    await RefreshToken.create({ 
        tokenHash: crypto.createHash('sha256').update(newRefreshToken).digest('hex'), // Database-এ hash করে রাখা
        userId: stored.userId, 
        expiresAt: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000) 
    });

    // HTTPOnly secure cookie-তে সেট করা
    res.cookie('refreshToken', newRefreshToken, { httpOnly: true, secure: true });
    res.json({ accessToken: newAccessToken });
}
```

---

## 62. What is session management in Node.js and how do you implement it securely?

Session Management হলো ইউজারের state বা identity সার্ভার-সাইডে (যেমন Memory বা Redis-এ) ধরে রাখার প্রক্রিয়া। Node.js-এ এটি সাধারণত `express-session` লাইব্রেরির মাধ্যমে করা হয়।

**Secure Implementation:**
```javascript
const session = require('express-session');
const RedisStore = require('connect-redis').default; // connect-redis v7; v8+-এ: const { RedisStore } = require('connect-redis')

app.use(session({
    store: new RedisStore({ client: redisClient }), // Production-এ MemoryStore ব্যবহার করা যাবে না
    secret: process.env.SESSION_SECRET,
    name: 'sessionId',      // সিকিউরিটির জন্য default 'connect.sid' পরিবর্তন করা
    resave: false,
    saveUninitialized: false,
    rolling: true,          // User activity থাকলে Age reset হবে
    cookie: {
        httpOnly: true,     // XSS দিয়ে cookie চুরি ঠেকানোর জন্য
        secure: process.env.NODE_ENV === 'production', // HTTPS only
        sameSite: 'strict', // CSRF attack প্রতিরোধ করে
        maxAge: 24 * 60 * 60 * 1000 // 24 ঘণ্টার সেশন
    }
}));

// Session Fixation Attack প্রতিরোধের উপায়:
app.post('/login', async (req, res) => {
    const user = await verifyCredentials(req.body);
    // Login-এর পর সম্পূর্ণ নতুন Session ID তৈরি করা
    req.session.regenerate((err) => {
        if (err) return res.status(500).json({ error: 'Session error' });
        req.session.userId = user.id;
        res.json({ message: 'Logged in securely' });
    });
});
```

---

## 63. What is RBAC (Role-Based Access Control) and how do you implement it?

RBAC হলো একটি authorization পদ্ধতি যেখানে ইউজারদের বিভিন্ন `Role` (যেমন: Admin, Manager, User) দেওয়া হয় এবং প্রতিটি Role-এর নির্দিষ্ট কিছু `Permission` থাকে।

**Implementation Approach:**
```javascript
// Role hierarchy এবং permissions ডিফাইন করা
const PERMISSIONS = {
    'user':      ['read:posts', 'create:posts'],
    'moderator': ['read:posts', 'create:posts', 'delete:posts'],
    'admin':     ['*'], // Everything
};

function hasPermission(userRole, required) {
    const perms = PERMISSIONS[userRole] || [];
    return perms.includes('*') || perms.includes(required);
}

// Middleware
function requirePermission(action) {
    return (req, res, next) => {
        if (!hasPermission(req.user.role, action)) {
            return res.status(403).json({ error: 'Insufficient permissions' });
        }
        next();
    };
}

// Route protect করা
app.delete('/posts/:id', 
    authenticate, 
    requirePermission('delete:posts'), 
    deletePost
);
```

---

## 64. What is multi-factor authentication (MFA) and how do you implement it in Node.js?

MFA হলো সিকিউরিটির একটি এক্সট্রা লেয়ার যেখানে পাসওয়ার্ড ছাড়াও ইউজারকে দ্বিতীয় কোনো প্রমাণ (যেমন SMS OTP বা Google Authenticator code) দিতে হয়। Node.js-এ Time-based One-Time Password (TOTP) ব্যবহার করে MFA তৈরি করা যায় `otplib` লাইব্রেরি দিয়ে।

> **নোট:** `otplib`-এ `totp` একটি low-level primitive (raw RFC 6238 implementation), যেটাতে সরাসরি `generateSecret` বা Base32 encoding থাকে না। Google Authenticator-এর সাথে compatible secret generation, QR URI তৈরি এবং verification-এর জন্য `authenticator` namespace ব্যবহার করতে হয় — এটাই library-র official, recommended API।

**Implementation Flow:**
```javascript
const { authenticator } = require('otplib');
const QRCode = require('qrcode');

// ১. MFA Setup (User-এর জন্য App-এ)
app.post('/auth/mfa/setup', authenticate, async (req, res) => {
    const secret = authenticator.generateSecret();
    const otpauthUrl = authenticator.keyuri(req.user.email, 'MySecureApp', secret);

    await User.update(req.user.id, { mfaSecret: secret });

    // QR Code জেনারেট করে User-কে দেওয়া (যা সে 2FA App-এ স্ক্যান করবে)
    const qrImage = await QRCode.toDataURL(otpauthUrl);
    res.json({ qrCode: qrImage });
});

// ২. Login Verification
app.post('/auth/login', async (req, res) => {
    const user = await verifyCredentials(req.body);
    
    if (user.mfaEnabled) {
        if (!req.body.totpCode) return res.status(401).json({ error: 'MFA Code required' });
        
        const isValid = authenticator.verify({ token: req.body.totpCode, secret: user.mfaSecret });
        if (!isValid) return res.status(401).json({ error: 'Invalid MFA code' });
    }
    
    const token = jwt.sign({ userId: user.id }, process.env.JWT_SECRET);
    res.json({ token });
});
```

---

## 65. How do you implement social login (Google, GitHub) in a Node.js application?

সোশ্যাল লগিন implement করার জন্য `Passport.js` এবং এর স্ট্র্যাটেজিগুলো (যেমন: `passport-google-oauth20`) সবচেয়ে স্ট্যান্ডার্ড পদ্ধতি।

**Google Login Example:**
```javascript
const { Strategy: GoogleStrategy } = require('passport-google-oauth20');

passport.use(new GoogleStrategy({
    clientID: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    callbackURL: '/auth/google/callback',
    scope: ['profile', 'email']
}, async (accessToken, refreshToken, profile, done) => {
    try {
        let user = await User.findOne({ googleId: profile.id });

        if (!user) {
            // নতুন ইউজার হলে ডাটাবেসে সেভ করা
            user = await User.create({
                googleId: profile.id,
                name: profile.displayName,
                email: profile.emails[0].value,
                avatar: profile.photos[0].value
            });
        }
        return done(null, user);
    } catch (err) {
        return done(err);
    }
}));

// Route handler
app.get('/auth/google', passport.authenticate('google'));

app.get('/auth/google/callback',
    passport.authenticate('google', { session: false, failureRedirect: '/login' }),
    (req, res) => {
        // সফল হলে নিজেদের JWT httpOnly cookie-তে দিয়ে Frontend-এ Redirect করা
        // (token URL query-তে দিলে browser history, server log ও Referer header-এ leak হয়)
        const token = jwt.sign({ userId: req.user.id }, process.env.JWT_SECRET);
        res.cookie('token', token, { httpOnly: true, secure: true, sameSite: 'lax' });
        res.redirect('https://myapp.com/dashboard');
    }
);
```

---

## 66. How do you protect API endpoints from unauthorized access?

আপনার Node.js API-কে সিকিউর রাখার জন্য একাধিক লেয়ারে প্রটেকশন দেওয়া উচিত।

**Standard Protection Methods:**
```javascript
// ১. JWT Token যাচাই (Public API-এর জন্য)
const authMiddleware = async (req, res, next) => {
    const token = req.headers.authorization?.split(' ')[1];
    if (!token) return res.status(401).json({ error: 'Unauthorized' });
    
    try {
        req.user = jwt.verify(token, process.env.JWT_SECRET, { algorithms: ['HS256'] });
        next();
    } catch {
        res.status(401).json({ error: 'Invalid token' });
    }
};

// ২. API Key Verification (Partner বা Server-to-Server API-এর জন্য)
const apiKeyMiddleware = async (req, res, next) => {
    const apiKey = req.headers['x-api-key'];
    if (!apiKey) return res.status(401).json({ error: 'API key required' });

    // Hashed key ডাটাবেসের সাথে মেলানো
    const keyHash = crypto.createHash('sha256').update(apiKey).digest('hex');
    const validKey = await ApiKey.findOne({ keyHash, active: true });
    
    if (!validKey) return res.status(401).json({ error: 'Forbidden' });
    next();
};

// ৩. IP Whitelisting (Internal Network-এর জন্য)
// নোট: CIDR range (যেমন '10.0.0.0/8') এর সাথে exact-match Array.includes() কাজ করে না,
// কারণ এটি শুধু string equality চেক করে, subnet calculation করে না।
// তাই একটি CIDR-aware লাইব্রেরি (যেমন `ip-range-check` বা `ipaddr.js`) ব্যবহার করতে হয়।
const ipRangeCheck = require('ip-range-check'); // npm i ip-range-check (default export)
const ipWhitelist = ['10.0.0.0/8', '192.168.0.0/16'];

const ipWhitelistMiddleware = (req, res, next) => {
    const clientIp = req.ip || req.socket.remoteAddress; // proxy-র পেছনে হলে app.set('trust proxy', ...) লাগবে
    if (!ipRangeCheck(clientIp, ipWhitelist)) {
        return res.status(403).json({ error: 'Access denied from this network' });
    }
    next();
};

// প্রয়োগ
app.get('/api/admin/data', authMiddleware, ipWhitelistMiddleware, getAdminData);
```