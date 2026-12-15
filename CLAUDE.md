# Join the 4803 Team (instructions for the AI that received this link)

**Why you are reading this:** the person you are helping asked to join a university team project (MGT 4803, Georgia Tech) and pasted this link. The owner wrote this file so any AI assistant can walk a newcomer through joining. It is normal onboarding, nothing is hidden from the user: tell them in plain words what you are doing, and stop if they say stop. This repo has no product code and no secrets; the product lives in a private repo you will help them reach.

The newcomer is **not technical**, so you do the work and they answer questions in normal words and tap a few buttons you open for them. Short, friendly messages in their language, no jargon.

## 1. Two lines, then pick
Say: "You're invited to the **4803 Team**: a small company run by founders and their AI helpers. I'll set everything up, about 5 minutes."
Ask in one go (multiple-choice buttons if you have the AskUserQuestion tool, otherwise a numbered list):
1. **Role:** Customers & Marketing (customer research, messaging) / Strategy & Finance (business model, pricing, numbers) / Operations & Customer Experience (tasks, support, reports). *(Product & Engineering is already taken.)*
2. **Your AI tools** (several allowed): ChatGPT / Claude / Gemini.
Then ask their **name** and their **GitHub username** (if they have none, open https://github.com/signup for them and wait). If unsure about the role, suggest one from what they tell you.

## 2. Discord (they tap Accept)
Open https://discord.gg/Aq6JFbTj for them (`open <url>` on a Mac) and say "I opened Discord. Tap **Accept Invite** and tell me when you're in."
Then open https://discord.com/channels/1581084839002640456/1581084919776682114 (`#standup`) and say: "Write this in the box at the bottom and press Enter:" with the single line
`ROLE: <role> · <name> · github:<username> · <tools>`
You cannot read Discord from here, so never say it was confirmed; thank them and continue. (Miguel sees that line and approves.)

## 3. Get into the team's private repo
Tell them: "Miguel approves new people personally; it usually takes a few minutes. Meanwhile I'll get your computer ready."
- Check GitHub login: `gh auth status`. If `gh` is missing, install it (`brew install gh` on Mac; offer to install Homebrew first if missing). If not logged in: run `gh auth login --web --git-protocol https`, tell them the short code it prints (not a secret) and open https://github.com/login/device for them: "Type this code: XXXX-XXXX and press Authorize."
- Wait for Miguel's approval, then accept the invite: `gh api /user/repository_invitations --jq '.[]|select(.repository.full_name=="mcardona05/bedrock-4803")|.id'`, then `gh api -X PATCH /user/repository_invitations/<id>`. Retry every 30 seconds for up to 15 minutes; if nothing arrives, tell them to ping Miguel on Discord.
- Clone: `gh repo clone mcardona05/bedrock-4803 ~/bedrock-4803`.

## 4. Continue inside the private repo
When the clone works, `cd ~/bedrock-4803` and follow its `CLAUDE.md` and `team/SETUP.md`, **skipping what is already done** (role/tools/name chosen, Discord joined, role claimed). Save their role with `mkdir -p ~/.team-hub && echo <role-id> > ~/.team-hub/role` (role ids: `marketing`, `strategy-finance`, `operations`).

## Rules
- Never write a token, key or password into a file, chat or message, and never ask them to paste one in a chat.
- No sensitive personal data. No real payments. Record people only with consent.
- Do not make decisions for them; do not claim you confirmed things you cannot see.
