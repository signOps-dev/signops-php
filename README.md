# signops/signops-php

[SignOps](https://signops.dev) for PHP: email OTP (6-digit sign-in codes by email, sent from your own domain), passkeys, push approval of logins, authenticator codes, push notifications to Android, iOS and the web, and webhooks, on one API key and your own user ids. Docs: https://signops.dev/docs/

```sh
composer require signops/signops-php
```

```php
use SignOps\SignOps;

$signops = new SignOps(getenv('SIGNOPS_KEY')); // sk_live_... or sk_test_...

// Email OTP: SignOps makes the 6-digit code, emails it from your domain and checks it. Keep otp_id on your server.
$sent = $signops->otp->send(['email' => 'user@example.com', 'app_name' => 'Your App']);
$check = $signops->otp->verify($sent['otp_id'], $request->input('code')); // $check['valid']; 10 minutes, 5 tries

$signops->devices->add(['user_id' => 'usr_8f21c4', 'token' => $fcmToken, 'platform' => 'android']);
$signops->push->send(['user_id' => 'usr_8f21c4', 'title' => 'Your order is out for delivery', 'body' => 'Ravi is 10 minutes away.']);

$challenge = $signops->approve->create(['user_id' => 'usr_8f21c4', 'context' => 'Sign in from Chrome on Windows']);
$result = $signops->approve->wait($challenge['id'], 120); // show $challenge['match'] on your login page first

$check = $signops->passkeys->verify($request->input('signops_token'));
$event = $signops->webhooks->verify($request->getContent(), $request->header('SignOps-Signature')); // SIGNOPS_WEBHOOK_SECRET
```

Results are arrays. Errors throw `SignOps\SignOpsException` with `status`, `errorCode` and the message. Every POST carries an `Idempotency-Key`, so retries never send twice. PHP 8.1 or later with curl.

A full Laravel email OTP walkthrough, run in Laravel 13: [signops.dev/blog/laravel-email-otp](https://signops.dev/blog/laravel-email-otp/). Email OTP is 1,000 codes a month free, then Rs 0.025 a code ($1 per 1,000 outside India).
