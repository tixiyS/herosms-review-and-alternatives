# herosms-review-and-alternatives
# HeroSMS Review: API, Refunds and Alternatives (vs Tiger SMS)

[HeroSMS](https://hero-sms.com) (hero-sms.com, also searched as "Hero SMS" or "SMS Hero") is an SMS activation service that sells temporary numbers for one-time verification. It drew a lot of attention after SMS-Activate shut down in late December 2025: HeroSMS says its platform is powered by SMS-Activate's technical infrastructure, and many former SMS-Activate users ended up there.

This review covers what HeroSMS offers, how its refunds and API work, what users report, and how it compares with [Tiger SMS](https://tiger-sms.com/?utm_source=blog&utm_medium=article&utm_content=ad401&utm_term={keyword}), an alternative with non-VoIP numbers and a fully documented [SMS-Activate-compatible API](https://tiger-sms.com/api).

> **Disclosure:** this repository is maintained by the Tiger SMS team. Every claim about HeroSMS comes from its official website, checked in November 2026, or is clearly marked as a user report. Services change, so verify current terms before buying.

## Contents

- [What is HeroSMS?](#what-is-herosms)
- [How HeroSMS works](#how-herosms-works)
- [HeroSMS and SMS-Activate](#herosms-and-sms-activate)
- [What users report](#what-users-report)
- [HeroSMS strengths](#herosms-strengths)
- [HeroSMS vs Tiger SMS](#herosms-vs-tiger-sms)
- [Where Tiger SMS wins](#where-tiger-sms-wins)
- [Switching to the Tiger SMS API](#switching-to-the-tiger-sms-api)
- [FAQ](#faq)
- [Sources](#sources)

## What is HeroSMS?

According to its website, HeroSMS offers:

- numbers in 180+ countries;
- numbers for 700+ sites and applications, plus an "Any other" option for unlisted services;
- numbers for one-time verification valid within 20 minutes;
- an automatic refund to your balance if no SMS arrives in that window;
- verification by call and voice bot, not just SMS;
- a "Full rent" category for renting numbers;
- an API with a "Get API key" option for developers;
- support through Telegram channels.

Starting prices on the homepage begin below one cent for some services, with discounts tied to top-up levels.

## How HeroSMS works

HeroSMS describes a five-step flow:

1. Register.
2. Top up your balance.
3. Select the service and country.
4. Buy the number.
5. Receive the code in your personal account.

The site lists numbers in two groups, "Physical numbers" and "Virtual numbers," but doesn't define the difference, and it doesn't say whether its numbers are non-VoIP.

## HeroSMS and SMS-Activate

HeroSMS says its platform is "powered by SMS-Activate technical infrastructure." Third-party client libraries for HeroSMS describe its API as compatible with the SMS-Activate protocol. HeroSMS's own [API page](https://hero-sms.com/api) loads its documentation dynamically, so we couldn't read the endpoint list, webhook options, or rate limits directly when we checked.

## What users report

User reviews on [Trustpilot](https://www.trustpilot.com/review/hero-sms.com) are mixed, and they're opinions, not verified facts:

- Some users say SMS-Activate balances under $30 had to be moved to HeroSMS rather than withdrawn.
- Others report the transfer went smoothly with a promo code.

If you're deciding where to keep a balance, read recent reviews and start with a small top-up.

## HeroSMS strengths

To be fair, HeroSMS has real advantages:

- **Large service catalog:** 700+ sites and apps.
- **Voice verification:** codes by call and voice bot.
- **Automatic refunds:** no SMS within 20 minutes means the money returns to your balance.
- **Rental option:** a "Full rent" category.
- **Low starting prices** on popular services.

## HeroSMS vs Tiger SMS

| | Tiger SMS | HeroSMS |
|---|---|---|
| Number type | Non-VoIP, live operator SIM cards | "Physical" and "Virtual" categories, not defined; non-VoIP not stated |
| Countries | 260+ | 180+ |
| Services | 200+ | 700+ |
| Refund if no code | Pay only for received SMS; instant refund to balance when you cancel | Automatic refund if no SMS within 20 minutes |
| Multiple SMS | Numbers that support multi-SMS are marked at purchase | Not stated |
| Voice verification | SMS | SMS, call, and voice bot |
| Rental | Built for registration | "Full rent" category |
| Registration | Email only | Registration required; details not listed |
| Payment methods | Bank cards, e-money, cryptocurrency | Not stated on homepage |
| API format | SMS-Activate compatible (`handler_api.php`) | Described by third-party libraries as SMS-Activate compatible |
| Public OpenAPI spec | Yes, downloadable | Not found on the API page when checked |
| Incoming SMS webhook | Yes | Not confirmed |
| Documented rate limits | `Too Many Requests` + `Retry-After` | Not confirmed |
| Support | 24/7 | Telegram channels |

## Where Tiger SMS wins

**1. You know what number you're getting.** Tiger SMS states that every number is a live operator SIM and non-VoIP, the type strict services expect. HeroSMS splits numbers into "Physical" and "Virtual" without defining them.

**2. Faster refunds on failed attempts.** On Tiger SMS, cancel a number that hasn't received a code and the money returns to your balance instantly. On HeroSMS, the automatic refund comes after the 20-minute window.

**3. More countries.** 260+ on Tiger SMS versus 180+ on HeroSMS. That matters when you need a specific country for a signup.

**4. An API you can read before you build.** Tiger SMS publishes a downloadable [OpenAPI spec](https://tiger-sms.com/api/openapi.json) and a [Postman collection](https://tiger-sms.com/api/postman.json) that list every action, parameter, response, and error, including the incoming SMS webhook and rate-limit behavior. You can plan your integration before you top up.

**5. Clear payment options and registration.** Tiger SMS accepts bank cards, e-money, and cryptocurrency, and registration takes only an email.

### Where HeroSMS may suit you better

- You need a niche service that isn't in Tiger's catalog.
- You need verification by phone call.
- You need a rented number rather than a one-time activation.

## Switching to the Tiger SMS API

If your scripts already send SMS-Activate-style requests (a `handler_api.php` endpoint with an `action` parameter), switching to [Tiger SMS](https://tiger-sms.com/?utm_source=blog&utm_medium=article&utm_content=ad401&utm_term={keyword}) is mostly configuration. Check your current requests against the table below, then change the base URL and key.

| Task | Tiger SMS request | Response |
|---|---|---|
| Balance | `action=getBalance` | `ACCESS_BALANCE:12.3400` |
| Prices and stock | `action=getPrices&service=...&country=...` | JSON by country and service, with cost and count |
| Get a number | `action=getNumber&service=...&country=...` | `ACCESS_NUMBER:<id>:<phone>` |
| Check for the code | `action=getStatus&id=...` | `STATUS_WAIT_CODE` or `STATUS_OK:<code>` |
| Cancel | `action=setStatus&id=...&status=8` | `ACCESS_CANCEL` |

**Base URL:** `https://api.tiger-sms.com/stubs/handler_api.php`. The key goes in the `api_key` parameter.

Service codes and country IDs can differ between providers. Pull Tiger's current lists with `getServicesList` and `getCountries` instead of reusing old values. For example, Telegram is `tg`, WhatsApp is `wa`, and the United States is `187`.

### Python example

```bash
pip install requests
export TIGER_SMS_API_KEY="your_api_key"
```

```python
import os
import time

import requests

URL = "https://api.tiger-sms.com/stubs/handler_api.php"
KEY = os.environ["TIGER_SMS_API_KEY"]


def call(action: str, **params) -> str:
    while True:
        r = requests.get(URL, params={"action": action, "api_key": KEY, **params}, timeout=30)
        text = r.text.strip()
        if text == "Too Many Requests":
            time.sleep(int(r.headers.get("Retry-After", "5")))
            continue
        if text == "BAD_KEY":
            raise RuntimeError("Invalid or missing API key")
        return text


def get_code(service: str, country: int, timeout_s: int = 300) -> str | None:
    resp = call("getNumber", service=service, country=country)
    if not resp.startswith("ACCESS_NUMBER:"):
        raise RuntimeError(resp)  # NO_NUMBERS, NO_BALANCE, BAD_SERVICE, ...
    _, activation_id, phone = resp.split(":", 2)
    print("Use this number:", phone)

    deadline = time.time() + timeout_s
    while time.time() < deadline:
        status = call("getStatus", id=activation_id)
        if status.startswith(("STATUS_OK:", "STATUS_WAIT_RETRY:")):
            return status.split(":", 1)[1]
        if status in ("ACCESS_CANCEL", "NO_ACTIVATION"):
            return None
        time.sleep(5)  # poll every few seconds, not faster

    late = call("setStatus", id=activation_id, status=8)  # cancel the unused number
    return late.split(":", 1)[1] if late.startswith("STATUS_OK:") else None


if __name__ == "__main__":
    print("Code:", get_code("tg", 187))
```

If a cancel request returns `STATUS_OK:<code>`, the SMS arrived just before the cancel, and the function returns that code. A cancel sent too early returns `EARLY_CANCEL_DENIED`; wait and try again.

Prefer push over polling? Subscribe to the incoming SMS webhook in your Tiger SMS account.

## FAQ

**What is HeroSMS?**
An SMS activation service at hero-sms.com with numbers in 180+ countries for 700+ sites and apps. It says it's powered by SMS-Activate's technical infrastructure.

**Is HeroSMS the same as SMS-Activate?**
HeroSMS says it runs on SMS-Activate's technical infrastructure. It doesn't describe itself as the same company or service.

**Does HeroSMS refund failed activations?**
Yes. According to its website, if no SMS arrives within 20 minutes, the money returns to your balance automatically.

**Does HeroSMS have an API?**
Yes. The site offers an API key for developers. Third-party libraries describe the API as compatible with the SMS-Activate protocol.

**What's a good Hero SMS alternative?**
[Tiger SMS](https://tiger-sms.com/?utm_source=blog&utm_medium=article&utm_content=ad401&utm_term={keyword}) offers non-VoIP numbers in 260+ countries, instant refunds when you cancel, and a fully documented SMS-Activate-compatible API with webhooks.

## Sources

- [HeroSMS](https://hero-sms.com) and [HeroSMS API page](https://hero-sms.com/api)
- [HeroSMS reviews on Trustpilot](https://www.trustpilot.com/review/hero-sms.com) (user opinions)
- [Tiger SMS](https://tiger-sms.com), [Tiger SMS API docs](https://tiger-sms.com/api), [Tiger SMS OpenAPI spec](https://tiger-sms.com/api/openapi.json)
