---
layout: post
section: tech
title: Online security
subtitle: Hacks are ramping up, here are a few things to protect yourself
date: 2026-12-15
published: true
categories: []
---

I'll start this post by saying: assume your personal information is available to anyone who wants to do you harm. There have been so many hacks and breaches that at this point your name, email address, home address, phone number, and Social Security number are all floating around, pretty easily accessible to people that operate in that world.

Here are some things that you should do today to help protect yourself. None of them are technically complex. Put another way, anyone who reads this should be able to do this.

1. **Set up [1Password](https://1password.com/).** There will be an option to download it and also to install it in your browser. Do both. This is the place that you'll keep all your other passwords.

   When you go to set it up, it'll make you create a password for your password vault. Make it a good one! And spend the time to memorize it. I can hear you groaning about having to memorize something else, but from here on out ***this will be the only password you need to memorize***.[^email]

2. **Each site should have a unique password.** Now that you have a password safe, you'll need to visit all the websites you frequent, and change your password. Each website should have a completely random, unique password. 1Password will helpfully generate a random password and offer to save it in the password safe.

   Why do this? If one site is hacked and all the passwords are downloaded, then hackers will try those same passwords on a bunch of other sites. This is called *[credential stuffing](https://www.cloudflare.com/learning/bots/what-is-credential-stuffing/)*.

   Remember: you don't care how hard the password is for you to type, because 99% of the time you're never typing it -- either 1Password is automatically filling it in for you, or you're doing a copy-paste. You never even see it most of the time.

3. **You need to use an authenticator app.** The ones you may be familiar with are from Google or Microsoft (there are others, too), where there's a six digit code for each site that you need to manually type in.

   You've probably heard the phrase "two factor" security. The common factors are:

   - A thing you have: a phone, a text message, a physical security key like work might make you carry
   - A thing you know: a password, PIN, or passphrase
   - A thing you are: verification that you are YOU, such as fingerprint or face scan

   So when a site wants you to do "two factor", it's usually looking to verify a thing you know (your password) and a thing you have (your authenticator code that comes from a device in your hands).

4. **1Password can be that authenticator app.** Honestly, it's kind of a pain getting the phone out, opening the authenticator app, scrolling to find the right site, then entering the six digit number. It's out of scope for this post, but 1Password can be your authenticator app. When you're editing an entry in 1Password, choose Add More and then pick One-time Password. *Note: yes, this is a security trade-off! This is less secure than using an authenticator app but more secure than not using an authenticator at all.*

5. **What is this passkey stuff I've been seeing?** You know how when you go to some websites, it asks if you want to set up a passkey, but you don't know what that is, so you either 1) click no so you can get on with your day, or 2) click yes so you can get on with your day?

   Passkeys are actually good, and you probably want to do it! It's a type of key that replaces both the "thing you have" and "thing you know" factors. With your 1Password set up and the 1Password plugged into your web browser, you should be automatically prompted to save the passkey to your password vault. With a passkey set up, that site usually won't prompt you for your six digit code anymore.

6. **Make sure that 1Password is secure.** Since it now holds the keys to the kingdom, make sure it's locked down. You've already set a strong password on it. Now go to the Apple App Store or Google Play Store and download Microsoft Authenticator. Then, back on [my.1password.com](https://my.1password.com), set up two factor authentication using that Microsoft Authenticator.

   Why have Microsoft Authenticator just for one app? Because if someone happens to get your 1Password password and secret key, they still can't unlock it on a new device without that six digit number that changes every 30 seconds.

7. **Freeze your credit files.** This one is US-oriented. As you know there are three major credit bureaus: [Experian](https://www.experian.com/), [TransUnion](https://www.transunion.com/), and [Equifax](https://www.equifax.com/). Assuming you're not buying a house or car or applying for a new credit card soon, then go to each of these sites and find where you can freeze your credit file. With your credit file frozen, someone (likely) won't be able to apply for a new loan or credit card using your name and social security number.

8. **Question everything.** It's trivial to spoof a voice. It's trivial to spoof a caller ID, so a call looks like it's coming from Google (btw: Google will NEVER call you about account security) or your bank. If someone calls and starts asking for information, tell them you'll call them back using the main phone number from their website. Don't respond to unsolicited texts, even to tell them to go away (if you respond, you're added to a list of 'live' numbers). With AI, these are strange times we live in, and we're just at the beginning, unfortunately.

There's an old joke that says you don't have to be faster than a bear, you just have to be faster than your friend. Put into a security context: your goal is not to be ultra-secure (to the point where you can't do anything online), you just have to be more secure than other people, so that you're a hard target instead of an easy one.

Hope this helps some people. If any parts are unclear or could use more explanation, let me know. Or if there are other tips you'd like to share, I can do a part 2.

[^email]: My exception to this is I feel strongly you should also memorize your email password and not keep it in the password safe. If someone somehow gets into your password vault, what you definitely don't want is them also being able to get into your email.
