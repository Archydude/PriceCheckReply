# Changelog

## 1.4.3
- Updated for Retail patch 12.1.7.

## 1.4.2
- Fixed: stays quietly out of the way in Retail dungeons, raids and battlegrounds when the game hides chat from addons, without errors or unnecessary background work.

## 1.4.1
- Fixed: numbers in chat like `tier 2 [Item]`, `r3 [Item]` or `+10 [Item]` are no longer mistaken for an item quantity.
- Fixed: account-bound, Warbound, and Warbound until equipped items are accurately reported as non-auctionable.

## 1.4.0
- **Craftonomics prices:** PriceCheck Reply can now answer with prices from **Craftonomics** (as a fallback in Automatic mode, as **Craftonomics only**, or when someone asks with `?pc craft [item]`).
- **Net after AH cut:** asking with `?pc net [item]` deducts the 5% auction house cut and notes `(after 5% cut)` on single items and multi-item totals.
- Fixed: a bare `?pc` with no item link is ignored, your own messages are recognized reliably on WoW Forever, Auctionator price ages still show when looked up by item ID, and multi-line replies stop cleanly if chat becomes restricted mid-reply.

## 1.3.0
- New option, Also say: a second TSM price next to the main one, like `(TSM market, lowest 22s)`, so the asker can tell whether today's price is above or below its usual value. For a stack it's the price of one; several items get both totals. Off by default.
- Price names in answers are shorter: `TSM market`, `TSM lowest` and `TSM region avg`.
- Guild chat and officer chat are now on/off options, Answer guild chat by whisper and Answer officer chat by whisper. The game doesn't let addons write in those chats, on Retail as well as WoW Forever, so those answers were already whispers; now the options say so. If you had either chat answered, it stays on.
- New `/pricereply selftest`: for 5 minutes your own requests in chat get answered like anyone else's, so you can try it alone.

## 1.2.2
- Fixed: after you opened PriceCheck Reply's options, the game's own options could show the error "AddOn 'PriceCheckReply' tried to call the protected function 'IsUserOAuthed()'".

## 1.2.1
- Fixed an error when opening the options during combat ("tried to call the protected function 'OpenSettingsPanel()'"). The options now open as soon as the fight ends.

## 1.2.0
- Ask about several items and get the total: `?100[Copper Bar] 100[Handful of Copper Bolts]` answers with the total first, `Total: 1g 95s for 2 items (TSM market value)`, then each item on its own. Items with no price are left out of the total, and it says so.
- New options: TSM's region sale rate and how many sell per day, added to each price, like `(region sale rate 94%, region sells 2,847/day)`. Off by default.
- Fixed: the lines of a long answer could reach the asker out of order.

## 1.1.3
- Party and raid requests on WoW Forever are answered in party and raid chat again. Only guild and officer requests are whispered there, since those are the chats Forever's realms close to addons.
- Fixed: on WoW Forever, when several of you in a party had the addon, a request could get two answers or none. Now it gets one.

## 1.1.2
- Fixed: on WoW Forever, guild, officer, party and raid requests caused an "action blocked" error and got no answer. Forever's realms don't let addons write in chat, so on realms like that those requests are now answered by whisper. Each player there with the addon whispers the asker, since the addons can't agree on one answerer. Where the realm allows addon chat, nothing changes.

## 1.1.1
- Works on every version of WoW again: Retail, Mists of Pandaria Classic, TBC Anniversary, WoW Forever and Classic Era.

## 1.1.0
- The old-school way of asking works too: `?[Linen Cloth]`, a question mark right before the item link. Everyone with the addon answers it, and a question mark in normal chat, like `anyone have [Linen Cloth]?`, doesn't count.
- More ways to ask about a stack: `?x20 [Linen Cloth]`, `20 ?[Linen Cloth]`, and a plain number at the end of the message, like `?pc [Linen Cloth] 20`.

## 1.0.0
- First release: when a friend or guild mate whispers you `?pc` with an item link, they get the item's price back from TSM or Auctionator, like `[Linen Cloth]: 25s 30c (TSM market value)`.
- Ask about several items at once, or about a stack: `?pc 20 [Linen Cloth]` answers with the price of 20 and the price of one.
- Auctionator prices say how old they are, like `(Auctionator, updated 2h ago)`.
- Items that can't be sold on the auction house, like ones that bind when picked up, quest items and warbound items, are answered with that instead of a price, plus what a vendor pays.
- Askers can pick the price addon: `?pc tsm [Linen Cloth]` or `?pc auc [Linen Cloth]`.
- Choose who gets answered: friends, Battle.net friends, guild mates or anyone. Requests in guild, officer, party and raid chat can be answered in the same chat or by whispering the asker. When several of you in that chat have the addon, only one of you answers each request.
- Pick which TSM price to answer with.
- `/pricereply test` with an item link shows the answer you'd send, only to you.
