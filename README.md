# Meta Ads Audit & Optimizer

See what is wrong in your Facebook and Instagram ads and what to change first. Your AI assistant checks the whole account, finds ad sets that could get more or less budget, sorts your ads by idea, rewrites ad texts, shows where people leave between click and purchase, and plans one fair test at a time. Answers name the dates and say when there is too little data for a verdict.

"Optimizer" here means that the skills suggest changes and explain them. The plugin does not watch your account or change anything by itself.

This plugin is independent of Meta, Facebook and Instagram. They do not make, sponsor or endorse it.

## How to start

1. Install the plugin.
2. Choose where the numbers come from:
   - **Live data:** in the settings of your AI app, add an MCP connector that can read Meta Ads.
   - **Files:** export the Campaigns, Ad sets and Ads tables from Ads Manager for the same dates and add them to the chat. No connector is needed.
3. Ask one of the questions below. The checkup is a good first one, because it looks at tracking before anything else.

Copy rewrite and the test planner need no account access: a product page or a few facts are enough.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Check my Meta ads account and tell me what to fix first."
- "Which ad sets should get more budget, and which less?"
- "Which ideas in my ads bring results, and what should I make next?"
- "Rewrite my Facebook ad from this product page."
- "I get clicks but no sales. Where do people drop off?"
- "Plan an A/B test for two headlines with a budget of 2,000."

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `meta-ads-account-checkup` | "Audit my Facebook ads" | A ranked fix list, tracking first, with the spend behind each problem |
| `meta-ads-budget-shift` | "Where should I move my budget?" | Raise, lower or hold for each line, with old and new amounts |
| `meta-ads-creative-review` | "Which of my ads work?" | Ideas and formats compared, plus 3 to 5 new ads to make |
| `meta-ads-copy-rewrite` | "Give me new headlines" | New texts next to the old ones, with a source for each claim |
| `meta-ads-funnel-check` | "Why does nobody buy?" | The step that loses most and what to look at there |
| `meta-ads-test-planner` | "How long should my test run?" | A one-page plan with budget, dates and the decision rule |

## What data each skill uses

| Data | Used for |
|---|---|
| Campaigns, ad sets and ads with spend and results | `meta-ads-account-checkup`, `meta-ads-budget-shift`, `meta-ads-creative-review` |
| Clicks, landing page views, carts, checkouts and purchases | `meta-ads-funnel-check` |
| Ad texts and images | `meta-ads-creative-review`, `meta-ads-copy-rewrite` |
| Your product page | `meta-ads-copy-rewrite`, `meta-ads-funnel-check` |
| Number of shop orders or leads, without names | `meta-ads-account-checkup`, `meta-ads-funnel-check` |

## Stay in control

The plugin contains only text instructions. It has no connector, scripts or hooks of its own. What your assistant can read or change depends on the connector you add.

Four skills only read or plan. Two can lead to a change, and only if your connector supports it: `meta-ads-budget-shift` can save a budget, and `meta-ads-copy-rewrite` can create a paused ad. Both show old and new, wait for your yes, save one item at a time and read it back. That is an instruction, not a technical lock. If you want no changes, use a connector that can only read.

The plugin cannot:

- see the code of your website or repair tracking;
- make images or videos;
- decide what Meta approves or how it delivers ads;
- prove that a sale happened because of an ad.

Thresholds in the skills are our rules of thumb, not rules from Meta.

## If something does not work

- **The assistant finds no data:** check that the connector is signed in and can see the right ad account, or add an export.
- **Many lines say "not enough data":** use a longer period, or wait.
- **Meta and your shop show different sales:** they count in different ways. Ask for the checkup.
- **A change cannot be saved:** your connector may only read. Use the table and edit in Ads Manager.

## Privacy and support

The plugin collects nothing and stores nothing. Remove customer names and contact data from files before you share them. See [PRIVACY.md](PRIVACY.md). For questions and problems, open an issue in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
