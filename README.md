# Recursive Research

**What happens once everyone else figures it out?**

Recursive Research is a skill for ChatGPT and Codex that tests a claim by following how people respond to it. A cheaper technology changes a supplier’s costs. The buyer asks for a better price. A competitor makes an offer. By the time the contract comes up for renewal, the original calculation may be answering the wrong question.

Use it to stress-test a strategy, investigate a policy, or find out who stands to gain from a change.

## Try it

In ChatGPT, type `@` and select **Recursive Research**. In Codex, start your prompt with `$recursive-research`. For first-time setup, see [Installation](#installation).

> Our depot handles 3,500 parcels a month for one customer. Automation would save us 40 cents per parcel and cost $900 a month. The customer wants a 20-cent discount at renewal. We can handle at most 4,000 parcels a month. Should we automate? Use only these hypothetical figures and tell me what to check before signing.

## A worked example

**The decision turns on whether the customer can get the discount anyway.**

Assume volume stays at 3,500 parcels and all other costs stay flat. Every figure below is a monthly change in the depot’s profit relative to today, in US dollars.

| Choice | Current price | 20¢ discount |
| --- | ---: | ---: |
| Keep the current process | $0 | −$700 |
| Automate | +$500 | −$200 |

At today’s price, automation saves \$1,400 before the monthly fee. The depot keeps **\$500**. A 20¢ discount transfers \$700 to the buyer. If the depot can keep today’s price only by sticking with its current process, automating and granting the discount would leave it **\$200 worse off**.

Can the depot make it up on volume? At 20¢ of net savings per parcel, the depot needs 4,500 parcels to cover the $900 fee. That exceeds capacity by 500 parcels.

Now suppose a competitor offers the same discount and the customer will switch unless the depot matches it. To keep the customer, the depot must choose between the two cells in the right column. **Automation improves monthly profit by $500 even though profit falls compared with today.**

The next step is to verify the competing offer. Does it cover the same volume, delivery times and service guarantees? That evidence tells the depot which comparison matters.

## How the research works

Each supported finding becomes the premise for the next question. The skill follows the one or two paths most likely to change the answer.

1. **Establish the baseline.** What would happen without the proposed change? What other options are actually available?
2. **Follow the response.** Who pays, who decides, and who can change the terms? What happens when they do?
3. **Test the strongest rival explanation.** Which observation would distinguish it from the original claim?
4. **Find the turning point.** What price, date, capacity limit or change in behavior would reverse the conclusion?

For real-world questions, the skill looks for primary sources, cites factual claims and separates observations from assumptions, estimates and predictions. It stops when the decision is clear, further effects are too small to matter, or the evidence runs out.

The default brief gives the **finding**, the **causal explanation**, the **strongest challenge** and **one concrete next check**. Ask for a longer report if you want the calculations and competing evidence in detail.

## More prompts to try

### Robotics and manufacturing

> Suppose the price of industrial robots falls by half over five years. Who gains bargaining power if integration and maintenance still take just as long? Identify the first sign that the bottleneck is moving again.

### Public policy

> Did London’s congestion charge deliver lasting relief in the original charging zone between 2003 and 2007? Compare vehicle counts with travel delays. Cite primary sources and explain what we can infer about conditions without the charge.

### Trade finance

> Assume a bank can verify shipping documents in minutes. What might still delay payment to an exporter under a letter of credit? Map who controls that step and name the timestamps we would need to test your answer.

For a real decision, include the alternatives, time horizon and evidence you want considered. For a thought experiment, say which assumptions to hold fixed. If a missing source could change the conclusion, the brief flags the gap.

## Installation

**ChatGPT**

If your workspace allows skill uploads, open **Plugins → Skills → Add → Upload from your computer** and select the skill ZIP. Availability depends on your account and workspace settings. [ChatGPT setup guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

**Codex CLI or IDE**

Extract the archive into one of the following folders. Place `SKILL.md` directly inside `recursive-research/` and keep the subfolders alongside it. Run `/skills` to check that it appears. [Codex setup guide](https://learn.chatgpt.com/docs/build-skills)

| Scope | Destination |
| --- | --- |
| All your projects | `~/.agents/skills/recursive-research/` |
| One repository | `.agents/skills/recursive-research/` at the repository root |

## Inside the package

| File | Purpose |
| --- | --- |
| `SKILL.md` | Research instructions, stopping rules and brief format |
| `references/evidence-tests.md` | Ways to distinguish competing explanations and reconcile conflicting sources |
| `references/thresholds.md` | Break-even calculations, timing, capacity and who keeps the gains |
| `agents/openai.yaml` | Display name, starter prompt and invocation settings |
| `assets/icon.svg` | Skill icon |

The skill runs without additional scripts or a separate API key. Access to web research and private sources depends on the tools and permissions available in your session.
