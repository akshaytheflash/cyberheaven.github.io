---
title: 'The Complete Guide to Staying Safe on the Internet: Accounts, Phishing, Devices & Privacy'
category: Tutorials
date: 2026-12-08
author: akshay-rajhans
excerpt: Staying safe online means closing the few doors attackers reuse. Passwords, MFA, phishing, scams, devices, networks and your footprint, point by point.
cover: ''
coverAlt: ''
tags: []
draft: false
---

Staying safe on the internet is less about knowing every threat and more about closing the handful of doors that attackers use over and over. Read enough incident reports and the root cause starts to look almost insultingly dull.

 A password reused from an old breach. A login page that looked right. An update that sat in the queue for three months. Nobody needed a clever exploit. So this guide goes through those doors one at a time. 

For each, we look at what the attacker sees, then at the fix, with the tools, settings and commands to do it. Where it helps, behaviours are mapped to MITRE ATT&CK, so you can connect this with the rest of what we cover on CyberHeaven.

## Who Are You Defending Against?

Before you change a single setting, work out who you're actually up against. Security advice without a threat model turns into a list of rules you follow out of anxiety. For most people, the realistic list is short:

1. **Opportunistic attackers:** They buy or download huge lists of leaked credentials and try them on every popular service. They don't know you and don't care. Whoever's password works, wins. This maps to [T1078 (Valid Accounts)](https://attack.mitre.org/techniques/T1078/) and [T1110.004 (Credential Stuffing)](https://attack.mitre.org/techniques/T1110/004/).
2. **Scammers:** They want money, and they get it by manipulating you rather than your computer. Fake bank calls, fake delivery texts. The technical side is trivial. The psychology is the real attack.
3. **Data brokers and trackers:** Not criminals, but they collect, combine and sell whatever you leave lying around. Scammers and stalkers later buy that same data to sound convincing.
4. **Targeted adversaries:** A stalker, an abusive partner, a hostile employer, a state. Different problem. This guide is still your baseline, but also read the [EFF's Surveillance Self-Defense](https://ssd.eff.org), and if the risk is serious, contact the [Access Now Digital Security Helpline](https://www.accessnow.org/help/).

Then ask one more question: _what would hurt most to lose?_ For most people the honest answer is the email account, the bank, the phone number and the cloud photos. Protect those first, then work outwards.

## Accounts and Passwords

Credential stuffing is the main reason accounts fall, so it's worth understanding. Picture one stolen key being tried on every lock in town. A small forum you joined in 2014 gets breached and leaks your email and password. Years later, an attacker tries that exact pair against your email, your shopping accounts and your streaming services. If you reused it anywhere, that door opens.

The fix isn't "make passwords harder". It's making every one of them different.

1. **Never reuse a password:** One password per account, no exceptions. If you only adopt one habit from this entire guide, make it this one.
2. **Use a password manager:** Nobody can remember 100 unique passwords, so people reuse. Let a tool remember them. [Bitwarden](https://bitwarden.com) is open source and works across devices. [KeePassXC](https://keepassxc.org) keeps everything in a local file if you'd rather skip the cloud. Don't spend a week comparing them. The best manager is the one you'll actually open.
3. **Length beats complexity:** NIST's [SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) dropped forced complexity rules and routine password changes, because they pushed people toward predictable patterns like `Summer2026!`. It favours length and checking passwords against known breach lists. For sites, let the manager generate 16+ random characters. For the master password, use a passphrase of 4 to 6 random words (pick them with dice if you can). It's easy to type and hard to guess.
4. **Protect the master password and the recovery path:** The master password never gets reused and never gets stored in the manager itself. If your manager offers an emergency recovery kit, print it and keep it somewhere physically safe. Locking yourself out of everything is the most common way this goes wrong.
5. **Secure your email first:** Every "forgot password" link lands in your inbox, so whoever controls your email controls everything else. Give it a unique password and the strongest MFA available, and review the recovery phone number and backup address attached to it.
6. **Treat security questions as extra passwords:** Your mother's maiden name and your first school are often findable. Make up a random answer and store it in your manager like any other password.
7. **Check your breach exposure:** [Have I Been Pwned](https://haveibeenpwned.com) tells you which breaches included your email address. Change the password on every affected site, and anywhere you reused it. Its Pwned Passwords service uses k-anonymity, so only part of a password's hash is ever sent when a tool checks it.

_Note: A password manager is a single point of failure, and we deal with that in the limitations section. The answer is a strong master password plus MFA on the manager itself. It is not going back to reuse._

![](/media/20261210-134602.webp)

![](/media/20261210-134632.webp)

## Multi-Factor Authentication
 
MFA means a stolen password alone isn't enough. But MFA is not one thing, and the differences are exactly what attackers exploit. From strongest to weakest:
 
1. **Passkeys and FIDO2 security keys:** The login is cryptographically bound to the real website's domain, so a look-alike page simply can't use it. It's the only common type that resists real-time phishing proxies. For your email and your password manager, a hardware key is the best you can do. Check which services support passkeys at [passkeys.directory](https://passkeys.directory).
2. **Authenticator app codes (TOTP):** The six-digit code that changes every 30 seconds. Far better than SMS, and fine for most people. Its weakness is that a reverse-proxy phishing page can capture your code and replay it within seconds, which maps to [T1111 (MFA Interception)](https://attack.mitre.org/techniques/T1111/).
3. **Push approvals:** One tap to approve. Convenient, and easy to abuse. An attacker who already has your password can spam prompts until you tap "yes" just to make it stop, which is [T1621 (MFA Request Generation)](https://attack.mitre.org/techniques/T1621/). Turn on number matching where it's offered, and treat any prompt you didn't trigger as an active attack.
4. **SMS and voice codes:** Better than nothing, and miles better than no MFA at all. But phone numbers can be hijacked through SIM swapping ([T1451](https://attack.mitre.org/techniques/T1451/)) or intercepted. Use SMS only when nothing stronger exists.
 
**Rollout order:**
 
1. Email accounts
2. Password manager
3. Bank and financial accounts
4. Cloud storage and photo backups
5. Social media
6. Everything else, using [2fa.directory](https://2fa.directory) to see what each site supports
 
**Don't skip recovery:** Save the backup codes in your password manager or print them. If you use hardware keys, register two and keep the spare somewhere safe. A lost authenticator with no backup codes is a miserable way to learn this lesson.
 
## Phishing and Social Engineering
 
Phishing sits behind a huge share of real breaches, and strictly speaking it isn't a technical attack. The technical part is usually a login page copied from the real one. The actual exploit is a person in a hurry.
 
Nearly every phishing attempt pulls on one of three levers: **urgency** ("your account will be closed in 24 hours"), **authority** ("this is your bank, your boss, the tax office") or **fear** ("a suspicious login was detected"). What they all share is that you're being rushed. Rushing is the tell.
