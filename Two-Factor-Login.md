# Two-Factor Sign-in

Groundskeeper can ask for a second step when you sign in: a six-digit code
from an authenticator app on your phone (Microsoft Authenticator, Google
Authenticator, Authy, 1Password and the like all work). It uses the same
standard those apps use for every other site, so nothing extra is installed
anywhere. It is per person and optional.

## Turning it on

1. Sign in, open **Settings -> Users**, and find the **Two-factor sign-in**
   card.
2. Click **Set up two-factor sign-in**. A QR code appears. Scan it with your
   authenticator app, or type the secret shown beside it into the app by
   hand.
3. Enter the six-digit code the app now shows and click **Turn on**.
4. **Save the eight recovery codes** shown next. They appear once. Any one
   of them signs you in if you lose your phone, and each works only once.

<img src="https://groundskeeper.rsjsoftware.com/img/docs/two-factor-login.webp" alt="The Two-factor sign-in card on Settings, Users, showing it is Off, with a Set up two-factor sign-in button." width="1200" height="163" />

From then on, signing in asks for your password, then for the current code
from the app (or one of your recovery codes).

## Turning it off

On the same card, open *Turn off two-factor sign-in* and enter your password
and a current code. Both are needed on purpose, so a sign-in left open on a
desk cannot remove it.

## Lost your phone?

Use one of your recovery codes to sign in, then turn two-factor off and set
it up again on the new phone. If you have no recovery codes left, an
administrator can clear your two-factor from **Settings -> Users** with the
**Reset 2FA** button beside your name; you then sign in with your password
alone and set it up again. If you are the only administrator and have no
recovery codes, run `groundskeeper.exe --setup-admin` from an elevated prompt in the program folder on the server. After you type YES it makes another administrator without changing any existing account; sign in with it and reset your two-factor from **Settings -> Users**.

## Notes

- Two-factor belongs to your own named account, so you set it up while
  signed in as yourself.
- Codes depend on the phone's clock being roughly right (within about half a minute).
  If codes are refused, check the phone's time is set automatically.
- The QR code is generated on your Groundskeeper server; the secret never
  leaves it except to your phone.

_Last updated: 2026-11-19 (v0.197.2)_
