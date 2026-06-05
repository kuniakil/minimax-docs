> ## Documentation Index
> Fetch the complete documentation index at: https://platform.minimax.io/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Pay as You Go

> MiniMax Pay as You Go Pricing

Pay-as-you-go uses standard Open Platform API Keys and consumes your account balance by actual usage. Credits are a separate prepaid balance used through a Subscription Key with the same resource coverage as Token Plan. For Credits pricing and usage behavior, see [Token Plan pricing](/guides/pricing-token-plan).

## LLM

[Recharge Now](https://platform.minimax.io/user-center/payment/balance)

<Tabs>
  <Tab title="Standard">
    | Model                                                                                                                                                                                                              | Input                        | Output                       | Prompt caching Read          |
    | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------- | :--------------------------- | :--------------------------- |
    | **MiniMax-M3**<br />≤ 512k input tokens <span className="inline-flex items-center rounded-full bg-red-50 px-2 py-0.5 text-xs font-semibold text-red-700 dark:bg-red-900/30 dark:text-red-300">7-day 50% off</span> | ~~\$0.60~~ \$0.30 / M tokens | ~~\$2.40~~ \$1.20 / M tokens | ~~\$0.12~~ \$0.06 / M tokens |
    | **MiniMax-M3**<br />> 512k input tokens\*                                                                                                                                                                          | \$1.20 / M tokens            | \$4.80 / M tokens            | \$0.24 / M tokens            |

    \* Input tokens (including cache hits) above 512k are available in limited quantity for a limited time. Contact sales for access. Public availability is expected in the next few days.
  </Tab>

  <Tab title="Priority*">
    | Model                                                                                                                                                                                                              | Input                        | Output                       | Prompt caching Read          |
    | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------- | :--------------------------- | :--------------------------- |
    | **MiniMax-M3**<br />≤ 512k input tokens <span className="inline-flex items-center rounded-full bg-red-50 px-2 py-0.5 text-xs font-semibold text-red-700 dark:bg-red-900/30 dark:text-red-300">7-day 50% off</span> | ~~\$0.90~~ \$0.45 / M tokens | ~~\$3.60~~ \$1.80 / M tokens | ~~\$0.18~~ \$0.09 / M tokens |
    | **MiniMax-M3**<br />> 512k input tokens                                                                                                                                                                            | \$1.80 / M tokens            | \$7.20 / M tokens            | \$0.36 / M tokens            |

    \* Priority is enabled through the `service_tier` parameter. API requests receive priority scheduling to improve service stability in high-concurrency scenarios. Contact sales for early access; public availability is expected in the next few days.
  </Tab>
</Tabs>

| Model                      | Input            | Output           | Prompt caching Read | Prompt caching Write |
| :------------------------- | :--------------- | :--------------- | :------------------ | :------------------- |
| **MiniMax-M2.7**           | \$0.3 / M tokens | \$1.2 / M tokens | \$0.06 / M tokens   | \$0.375 / M tokens   |
| **MiniMax-M2.7-highspeed** | \$0.6 / M tokens | \$2.4 / M tokens | \$0.06 / M tokens   | \$0.375 / M tokens   |

<Accordion title="Legacy Models">
  | Model                      | Input            | Output           | Prompt caching Read | Prompt caching Write |
  | :------------------------- | :--------------- | :--------------- | :------------------ | :------------------- |
  | **MiniMax-M2.5**           | \$0.3 / M tokens | \$1.2 / M tokens | \$0.03 / M tokens   | \$0.375 / M tokens   |
  | **MiniMax-M2.5-highspeed** | \$0.6 / M tokens | \$2.4 / M tokens | \$0.03 / M tokens   | \$0.375 / M tokens   |
  | **MiniMax-M2.1**           | \$0.3 / M tokens | \$1.2 / M tokens | \$0.03 / M tokens   | \$0.375 / M tokens   |
  | **MiniMax-M2.1-highspeed** | \$0.6 / M tokens | \$2.4 / M tokens | \$0.03 / M tokens   | \$0.375 / M tokens   |
  | **MiniMax-M2**             | \$0.3 / M tokens | \$1.2 / M tokens | \$0.03 / M tokens   | \$0.375 / M tokens   |
</Accordion>

<Info>
  Note:

  1. The billing item is token count; the token-to-character ratio varies slightly depending on the usage scenario, subject to actual consumption
  2. Token to English word ratio (estimate): approximately 750 English words consume 1000 tokens
</Info>

## Audio

[Recharge Now](https://platform.minimax.io/user-center/payment/balance)

| API                     | Model            | Price              |
| :---------------------- | :--------------- | :----------------- |
| **T2A**                 | speech-2.8-turbo | \$60/M characters  |
| **T2A**                 | speech-2.8-hd    | \$100/M characters |
| **Rapid Voice Cloning** | All Models       | \$1.5 per voice    |
| **Voice Design**        | All Models       | \$3 per voice      |

<Accordion title="Legacy Models">
  | API     | Model                              | Price              |
  | :------ | :--------------------------------- | :----------------- |
  | **T2A** | speech-2.6-turbo / speech-02-turbo | \$60/M characters  |
  | **T2A** | speech-2.6-hd / speech-02-hd       | \$100/M characters |
</Accordion>

## Video

[Recharge Now](https://platform.minimax.io/user-center/payment/balance)

| Model                   | Price                      |
| :---------------------- | :------------------------- |
| MiniMax-Hailuo-2.3-Fast | \$0.19 per 768P, 6s video  |
| MiniMax-Hailuo-2.3-Fast | \$0.32 per 768P, 10s video |
| MiniMax-Hailuo-2.3-Fast | \$0.33 per 1080P, 6s video |
| MiniMax-Hailuo-2.3      | \$0.28 per 768P, 6s video  |
| MiniMax-Hailuo-2.3      | \$0.56 per 768P, 10s video |
| MiniMax-Hailuo-2.3      | \$0.49 per 1080P, 6s video |

<Accordion title="Legacy Models">
  | Model             | Price                      |
  | :---------------- | :------------------------- |
  | MiniMax-Hailuo-02 | \$0.28 per 768P, 6s video  |
  | MiniMax-Hailuo-02 | \$0.56 per 768P, 10s video |
  | MiniMax-Hailuo-02 | \$0.49 per 1080P, 6s video |
  | MiniMax-Hailuo-02 | \$0.10 per 512P, 6s video  |
  | MiniMax-Hailuo-02 | \$0.15 per 512P, 10s video |
</Accordion>

## Music

[Recharge Now](https://platform.minimax.io/user-center/payment/balance)

| Model             | Price                                       |
| :---------------- | :------------------------------------------ |
| Music-2.6         | \$0.15/up-to-5 minutes music (Limited Free) |
| Lyrics Generation | \$0.01/per song (Limited Free)              |

<Accordion title="Legacy Models">
  | Model      | Price                        |
  | :--------- | :--------------------------- |
  | Music-2.5+ | \$0.15/up-to-5 minutes music |
  | Music-2.5  | \$0.15/up-to-5 minutes music |
  | Music-2.0  | \$0.03/up-to-5 minutes music |
</Accordion>

## Image

[Recharge Now](https://platform.minimax.io/user-center/payment/balance)

| Model    | Price              |
| :------- | :----------------- |
| image-01 | \$0.0035 per image |

## MCP

[Recharge Now](https://platform.minimax.io/user-center/payment/balance)

| Model       | Input Price      |
| :---------- | :--------------- |
| **API-vlm** | \$0.06 / request |

When API-vlm is called through Token Plan, usage deducts from the included Token Plan credits quota according to its pay-as-you-go price. If the included quota is exhausted and purchased Credits are available, additional usage can be automatically covered by purchased Credits.
