# Urbania Welfare Donation Website

A multi-page charity website built for a hackathon around the Urbania Welfare Community Center. It presents the center's services, events and education programmes, and has pages for volunteering, registration and donations. It uses plain HTML, CSS and JavaScript with GSAP animations.

**Live demo:** https://hackathon-donation.netlify.app

> This is a hackathon prototype. Please do not send real money through the donation pages.

## Features

- Information pages: home, about, services, education, events, gallery and interfaith funeral services
- Contact, newsletter, volunteer and service forms that send through [Web3Forms](https://web3forms.com)
- Donation page with a UPI QR code, one-time or monthly choice, and a receipt layout
- Crypto donation page that shows a wallet address for the selected network
- Events page with a Townscript booking widget
- Page and scroll animations with GSAP and ScrollTrigger

## What works and what is a demo

| Part | Status |
|---|---|
| Contact, newsletter, services and volunteer forms | Sent through Web3Forms |
| Donation, event, education and volunteer application forms | Layout only, nothing is sent |
| UPI and crypto donation pages | Show payment details only. Payments are not checked, and the receipt is sample data |
| Razorpay and Strike buttons | Placeholder settings only |
| Login and admin dashboard | Sample screens without real accounts or data |

## Tech stack

- HTML, CSS and vanilla JavaScript
- GSAP 3.12 with ScrollTrigger
- Web3Forms and Townscript
- Netlify for hosting

## Getting started

```bash
git clone https://github.com/coderhormaz/urbania-welfare-donation.git
cd urbania-welfare-donation
npx serve .
```

You do not need `npm install`. `package.json` is left over from an earlier React setup that the site does not use.

## Project structure

```text
index.html                    home page
bank.html                     UPI donation page
donation-website/index.html   crypto donation page
*-registration.html           registration forms
loginpage.html, next-page.html   sample login and admin screens
script.js                     animations and payment button code
style.css, style-new.css      styles
```

## Possible improvements

- Connect a real payment gateway with server-side payment checks
- Send the remaining forms through Web3Forms or a small backend
- Remove unused files (`abbb.html`, `package.json`, `package-lock.json`)
- Add meta descriptions, and correct the sitemap address in `robots.txt`

## Author

Built by [Hormaz Daruwala](https://hormazdaruwala.com) ([@coderhormaz](https://github.com/coderhormaz)).

For a wallet-based version of the same idea, see [blockchain-donation-system](https://github.com/coderhormaz/blockchain-donation-system).
