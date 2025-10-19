<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Auth Demo — Email/Google/Phone (Firebase)</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial; background:#f6f8fa; color:#222; padding:24px;}
    .card{max-width:900px;margin:12px auto;padding:20px;background:#fff;border-radius:10px;box-shadow:0 6px 20px rgba(0,0,0,0.06);}
    h2{margin-top:0}
    .cols{display:flex;gap:16px;flex-wrap:wrap}
    .col{flex:1;min-width:260px}
    label{display:block;margin:8px 0 4px;font-size:0.9rem}
    input{width:100%;padding:8px;border-radius:6px;border:1px solid #ddd}
    button{margin-top:10px;padding:10px 12px;border-radius:8px;border:0;background:#2563eb;color:white;cursor:pointer}
    button.secondary{background:#f3f4f6;color:#111;border:1px solid #ddd}
    .small{font-size:0.85rem;color:#555}
    #user-info{margin-top:16px;padding:12px;border-radius:8px;background:#f3f4f6}
    .hidden{display:none}
  </style>
</head>
<body>

  <div class="card">
    <h2>Authentication demo (Firebase)</h2>
    <p class="small">Sign up / Login with Email, Google or Phone (SMS). Replace <code>firebaseConfig</code> with your project config.</p>

    <div class="cols">
      <!-- Email Sign up / Login -->
      <div class="col">
        <strong>Email / Password</strong>

        <label for="signup-email">Sign up — email</label>
        <input id="signup-email" type="email" placeholder="you@example.com" />

        <label for="signup-pass">Password</label>
        <input id="signup-pass" type="password" placeholder="Choose password" />

        <button id="btn-signup">Create account (Email)</button>

        <hr>

        <label for="login-email">Login — email</label>
        <input id="login-email" type="email" placeholder="you@example.com" />

        <label for="login-pass">Password</label>
        <input id="login-pass" type="password" placeholder="Your password" />

        <button id="btn-login" class="secondary">Login (Email)</button>
      </div>

      <!-- Google -->
      <div class="col">
        <strong>Google Sign-In</strong>
        <p class="small">Uses Firebase popup sign-in</p>
        <button id="btn-google">Sign in with Google</button>

        <hr>

        <!-- Phone -->
        <strong>Phone (SMS)</strong>
        <p class="small">Enter phone with country code, e.g. +91XXXXXXXXXX</p>
        <label for="phone-number">Phone number</label>
        <input id="phone-number" type="tel" placeholder="+1 555 555 5555" />

        <div id="recaptcha-container" style="margin-top:8px"></div>

        <button id="btn-send-sms" class="secondary">Send SMS code</button>

        <div id="sms-code-section" class="hidden" style="margin-top:8px">
          <label for="sms-code">Enter code</label>
          <input id="sms-code" type="text" placeholder="123456" />
          <button id="btn-verify-sms">Verify code</button>
        </div>
      </div>

      <!-- Status / user info -->
      <div class="col">
        <strong>Current User</strong>
        <div id="user-info" class="small">
          <div id="no-user">No user signed in.</div>
          <div id="user-details" class="hidden">
            <div><strong id="u-name"></strong></div>
            <div id="u-email"></div>
            <div id="u-phone"></div>
            <div style="margin-top:8px">
              <button id="btn-logout" class="secondary">Logout</button>
            </div>
          </div>
        </div>

        <hr>

        <strong>Notes</strong>
        <ul class="small">
          <li>Enable <strong>Google</strong> and <strong>Phone</strong> providers in Firebase Console.</li>
          <li>Add authorized domain (e.g. <code>localhost</code>) in Firebase Auth settings.</li>
          <li>For phone auth development use Firebase console <strong>Test phone numbers</strong> to avoid real SMS costs.</li>
        </ul>
      </div>
    </div>
  </div>

  <!-- Firebase SDK (v9 modular) -->
  <script type="module">
    // --- 1) Import Firebase modular SDK from CDN
    import { initializeApp } from "https://www.gstatic.com/firebasejs/9.22.2/firebase-app.js";
    import {
      getAuth,
      GoogleAuthProvider,
      signInWithPopup,
      createUserWithEmailAndPassword,
      signInWithEmailAndPassword,
      signOut,
      RecaptchaVerifier,
      signInWithPhoneNumber,
      onAuthStateChanged
    } from "https://www.gstatic.com/firebasejs/9.22.2/firebase-auth.js";

    // --- 2) Your Firebase config (replace with YOUR project's config)
    // You can find this in Firebase Console -> Project settings -> SDK setup
    const firebaseConfig = {
      apiKey: "YOUR_API_KEY",
      authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
      projectId: "YOUR_PROJECT_ID",
      appId: "YOUR_APP_ID",
      // other fields if present...
    };

    // Initialize app + auth
    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);

    // UI elements
    const signupEmailEl = document.getElementById('signup-email');
    const signupPassEl  = document.getElementById('signup-pass');
    const loginEmailEl  = document.getElementById('login-email');
    const loginPassEl   = document.getElementById('login-pass');
    const btnSignup     = document.getElementById('btn-signup');
    const btnLogin      = document.getElementById('btn-login');
    const btnGoogle     = document.getElementById('btn-google');
    const btnLogout     = document.getElementById('btn-logout');
    const noUserDiv     = document.getElementById('no-user');
    const userDetails   = document.getElementById('user-details');
    const uName         = document.getElementById('u-name');
    const uEmail        = document.getElementById('u-email');
    const uPhone        = document.getElementById('u-phone');

    // Phone auth elements
    const phoneInput = document.getElementById('phone-number');
    const btnSendSms  = document.getElementById('btn-send-sms');
    const smsCodeSection = document.getElementById('sms-code-section');
    const smsCodeInput = document.getElementById('sms-code');
    const btnVerifySms = document.getElementById('btn-verify-sms');

    // --- Email Sign up
    btnSignup.addEventListener('click', async () => {
      const email = signupEmailEl.value.trim();
      const pass  = signupPassEl.value;
      if (!email || !pass) { alert('Enter email and password'); return; }
      try {
        const userCred = await createUserWithEmailAndPassword(auth, email, pass);
        alert('Account created — welcome, ' + (userCred.user.email || ''));
      } catch (err) {
        console.error(err);
        alert('Sign up error: ' + err.message);
      }
    });

    // --- Email login
    btnLogin.addEventListener('click', async () => {
      const email = loginEmailEl.value.trim();
      const pass  = loginPassEl.value;
      if (!email || !pass) { alert('Enter email and password'); return; }
      try {
        await signInWithEmailAndPassword(auth, email, pass);
        alert('Logged in');
      } catch (err) {
        console.error(err);
        alert('Login error: ' + err.message);
      }
    });

    // --- Google sign-in (popup)
    btnGoogle.addEventListener('click', async () => {
      const provider = new GoogleAuthProvider();
      try {
        await signInWithPopup(auth, provider);
        // onAuthStateChanged will handle UI
      } catch (err) {
        console.error(err);
        alert('Google sign-in error: ' + err.message);
      }
    });

    // --- Logout
    btnLogout.addEventListener('click', async () => {
      try {
        await signOut(auth);
        alert('Signed out');
      } catch (err) {
        console.error(err);
        alert('Sign-out error: ' + err.message);
      }
    });

    // --- Phone auth: render invisible reCAPTCHA and send SMS
    // Make sure you enabled Phone provider in Firebase Console.
    // Also -> Add domain to Authorized domains.
    let confirmationResult = null;

    // Initialize reCAPTCHA (invisible)
    function initRecaptcha() {
      // if already created, return
      if (window.recaptchaVerifier) return window.recaptchaVerifier;
      // eslint-disable-next-line no-undef
      window.recaptchaVerifier = new RecaptchaVerifier('recaptcha-container', {
        size: 'invisible',
        callback: (response) => {
          // reCAPTCHA solved — will proceed with send
          console.log('reCAPTCHA solved');
        }
      }, auth);
      return window.recaptchaVerifier;
    }

    btnSendSms.addEventListener('click', async () => {
      const phone = phoneInput.value.trim();
      if (!phone) { alert('Enter phone number with country code'); return; }
      try {
        const verifier = initRecaptcha();
        // send SMS
        confirmationResult = await signInWithPhoneNumber(auth, phone, verifier);
        // show code input
        smsCodeSection.classList.remove('hidden');
        alert('SMS sent. Use test numbers in Firebase Console for development.');
      } catch (err) {
        console.error(err);
        alert('SMS send error: ' + (err.message || err));
      }
    });

    // Verify the SMS code
    btnVerifySms.addEventListener('click', async () => {
      const code = smsCodeInput.value.trim();
      if (!code || !confirmationResult) { alert('Enter code'); return; }
      try {
        const userCred = await confirmationResult.confirm(code);
        // signed in
        alert('Phone authentication successful: ' + (userCred.user.phoneNumber || ''));
        smsCodeSection.classList.add('hidden');
        smsCodeInput.value = '';
      } catch (err) {
        console.error(err);
        alert('Code verification error: ' + err.message);
      }
    });

    // --- Auth state observer: update UI when user signs in/out
    onAuthStateChanged(auth, (user) => {
      if (user) {
        noUserDiv.style.display = 'none';
        userDetails.classList.remove('hidden');
        uName.textContent = user.displayName || '(no name)';
        uEmail.textContent = user.email ? 'Email: ' + user.email : '';
        uPhone.textContent = user.phoneNumber ? 'Phone: ' + user.phoneNumber : '';
      } else {
        noUserDiv.style.display = 'block';
        userDetails.classList.add('hidden');
        uName.textContent = uEmail.textContent = uPhone.textContent = '';
      }
    });
  </script>
</body>
</html>
