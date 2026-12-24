---
name: roblox-player-safety
description: Builds Roblox experiences that are safe for young players by filtering all user-generated text through TextService on the server, respecting chat permissions with TextChatService, applying per-player policy checks with PolicyService, keeping maturity labels accurate and avoiding collection of personal information. Use when a user asks about Roblox text filtering, FilterStringAsync, custom name tags or signs, chat restrictions, PolicyService or GetPolicyInfoForPlayerAsync, paid random items or loot boxes, parental controls, maturity questionnaire, or making a Roblox game safe for kids.
---

# Roblox Player Safety

Make every place where players see each other's words or interact safe by default, and consistent with Roblox platform rules.

## When to use
- Any feature that shows text typed by one player to others: pet names, signs, guild names, custom chat, bios, notes.
- Features that depend on region or account settings: paid random items, trading, external links.
- Preparing an experience for review of its maturity label.

## When not to use
- Moderating players outside the experience or collecting their identity. Roblox handles accounts, age checks and parental controls at the platform level.

## Before you start
1. Read the current Roblox Creator Docs for `TextService`, `TextFilterResult`, `TextChatService` and `PolicyService`, and the Roblox Community Standards and Terms of Use. APIs and policy fields change; confirm names before writing code.
2. List every feature where player text, images or links can appear to others.
3. Ask whether the experience uses default `TextChatService` chat or a custom chat.

## Workflow
1. Inventory user-generated content. For each item record: who writes it, who sees it, when it is shown (now, later, to people who join later), and where it is stored.
2. Filter on the server only. Clients cannot filter. Send raw text to the server with a RemoteEvent or RemoteFunction, filter there, store or broadcast only the filtered result.

```lua
local TextService = game:GetService("TextService")

local function filterForEveryone(text, fromPlayer)
    local ok, result = pcall(function()
        return TextService:FilterStringAsync(text, fromPlayer.UserId, Enum.TextFilterContext.PublicChat)
    end)
    if not ok then
        return nil            -- filter failed: do not show the text
    end
    local ok2, filtered = pcall(function()
        return result:GetNonChatStringForBroadcastAsync()
    end)
    return ok2 and filtered or nil
end
```

   For text shown to one specific player, use `GetNonChatStringForUserAsync(toUserId)`. For chat messages in a custom chat, use `GetChatForUserAsync(toUserId)`. Fail closed: if filtering errors, show nothing or a placeholder.
3. Stored text. Filter again when the text is shown to a different audience later, because filtering depends on who sees it. Store the raw text only if needed and only on the server.
4. Chat permissions. Prefer the default `TextChatService`, which applies Roblox filtering and the user's chat settings. For custom chat or private messaging, check `TextChatService:CanUserChatAsync(userId)` and `CanUsersChatAsync(userIdFrom, userIdTo)` before allowing chat, and confirm these methods in the current docs.
5. Policy checks per player:

```lua
local PolicyService = game:GetService("PolicyService")
local ok, info = pcall(PolicyService.GetPolicyInfoForPlayerAsync, PolicyService, player)
if not ok then
    -- fail safe: treat as most restricted
end
-- fields include ArePaidRandomItemsRestricted, IsPaidItemTradingAllowed,
-- AllowedExternalLinkReferences, IsSubjectToChinaPolicies
```

   Hide or disable paid random items, trading and external link mentions when the policy says so. Check the docs for the current field list.
6. No personal information. Do not ask players for real names, ages, addresses, phone numbers, social handles or photos. Do not build features that move players to off-platform chat.
7. Keep Roblox's built-in menus and reporting available. Do not hide the Roblox menu or block the report flow.
8. Maturity label. Complete the Maturity and Compliance questionnaire in Creator Hub honestly, and update it when content changes.
9. Test: use the Studio test with multiple players, try inputs with personal info, links and slurs, and confirm what each player sees. Note that filtering in Studio may differ from live servers; test on a private live server too.

## Checks / Common mistakes
- Any `TextLabel.Text`, `BillboardGui` or `SurfaceGui` showing player input gets filtered text only.
- Filtering on the client or trusting a client's "already filtered" flag.
- Filtering once and reusing the result for a different audience or later players.
- Showing raw text when the filter call fails.
- Number-only or encoded input (such as codes) can still carry personal info; filter it too.
- Safety for minors is also a legal matter in many regions. Note that questions about compliance law need review by a qualified lawyer.

## Output
- The UGC inventory table with the filtering method for each item.
- Server scripts and RemoteEvent handlers implementing filtering and policy checks.
- A test checklist with results.
- A list of open questions for the developer (custom chat, stored text, maturity answers).
