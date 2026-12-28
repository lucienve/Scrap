# Scrap2 Main Module Bug Report

Audit of the **Scrap2** main module (`Scrap.toc`, `main/`, `window/`, `config/`,
`libs/*.xml`, `Bindings*.xml`, and `.upconfig`) at commit `45540f9` (version
`0.2 (beta)`).

Submodule internals under `libs/` are excluded from this report except where
their API contracts expose bugs in Scrap2's own code. All 11 submodules were
checked out; 10 match their pinned commits, and `libs/ItemSearch-1.3` was
inspected at `4027c97` (tag `1.3.17`) because its pinned commit
`f2386a87479000778ef51fb149cc84ea4d629917` no longer exists on the remote (see
[H-1](#h-1-broken-libsitemsearch-13-submodule-pin)).

## Summary

| Severity | Count | Bug IDs                                                                         |
| :------- | ----: | :------------------------------------------------------------------------------ |
| Critical |     3 | C-1, C-2, C-3                                                                   |
| High     |     7 | H-1, H-2, H-3, H-4, H-5, H-6, H-7                                               |
| Medium   |    15 | M-1, M-2, M-3, M-4, M-5, M-6, M-7, M-8, M-9, M-10, M-11, M-12, M-13, M-14, M-15 |
| Low      |     9 | L-1, L-2, L-3, L-4, L-5, L-6, L-7, L-8, L-9                                     |

---

## Critical

### C-1: `nil` crash, trade-timer bypass, and filter fallthrough in low-level gear classification

- **Location:** [main/api/classifier.lua](../main/api/classifier.lua#L70-L75)
  (`Classifier:Run`),
  [main/api/classifier.lua](../main/api/classifier.lua#L103-L113)
  (`Classifier:IsTemporaryTradable`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

```lua
elseif lowLevel then
	return not self:IsTemporaryTradable(location) and (
		(warbound and Scrap2.Filters.warboundGear) or
		(bound and Scrap2.Filters.soulboundGear)) or Scrap2.Filters.otherGear
end
```

```lua
function Classifier:IsTemporaryTradable(location)
	local bag, slot = location:GetBagAndSlot()
```

Three defects interact in this branch:

1. **Unowned-item `nil` crash:** When `Scrap2:GetTag(id)` is called without a
   bag `location` for an item not in the player's bags (for example, opening the
   Tag Picker on a chat link, Auction House row, or Encounter Journal tooltip),
   `ResolveLocation(id, nil)` returns `nil`. `IsTemporaryTradable(nil)` then
   raises `attempt to index local 'location' (a nil value)` at
   `location:GetBagAndSlot()`.
2. **Trade-timer bypass:** In Lua, `and` binds tighter than `or`. When
   `IsTemporaryTradable(location)` returns `true`, the left side evaluates to
   `false` and control falls through to `or Scrap2.Filters.otherGear`, tagging
   raid or dungeon loot with an active trade timer as `otherGear` (contradicting
   the v0.2 changelog).
3. **Soulbound and warbound fallthrough:** If `Scrap2.Filters.soulboundGear` or
   `Scrap2.Filters.warboundGear` is `nil` while `Scrap2.Filters.otherGear` is
   set (for example, Auctions `15`), bound items fall through to `otherGear`.

#### Steps to Reproduce

1. **Crash:** Ensure your character owns 0 copies of an uncommon or rare
   low-level armor/weapon item ID (for example, item level lower than equipped
   slot * `gearLvl`). Hover its tooltip (or run
   `/run print(Scrap2:GetTag(itemID))`).
   - **Actual:** Lua error in `IsTemporaryTradable`: attempt to index local
     `location` (a nil value).
   - **Expected:** No error; the classifier safely skips `IsTemporaryTradable`
     when `location` is `nil`.
2. **Trade-timer bypass:** Set `Scrap2Character.otherGear = 15` (Auctions) and
   `Scrap2Character.soulboundGear = 5` (Merchant). Hold a soulbound low-level
   dungeon/raid item whose tooltip contains `BIND_TRADE_TIME_REMAINING`. Call
   `Scrap2:GetTag(itemID, location)`.
   - **Actual:** Returns `15` (`otherGear`).
   - **Expected:** Returns `0` (not tagged while trade timer is active).
3. **Fallthrough:** Set `Scrap2Character.soulboundGear = nil`,
   `Scrap2Character.otherGear = 15`, and hold a non-tradable soulbound low-level
   piece of gear. Call `Scrap2:GetTag(itemID, location)`.
   - **Actual:** Returns `15` (`otherGear`).
   - **Expected:** Returns `0` (bound gear must not fall through to
     `otherGear`).

---

### C-2: Unbounded retry loop and unsafe delayed `UseContainerItem` when vendor or guild bank closes

- **Location:** [main/main.lua](../main/main.lua#L102-L117) (`Scrap2:UseItems`),
  [main/features/automation.lua](../main/features/automation.lua#L36-L40)
  (`Automation:PLAYER_INTERACTION_MANAGER_FRAME_SHOW`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

`Scrap2:UseItems` schedules a delayed recursive retry via `MutexDelay-1.0`
whenever `not tag.safe and count >= tag.limit` (Guild Bank uses `limit = 1`;
Merchant with Safe Sell disabled uses `limit = 12`). Because `MutexDelay-1.0`
has no cancel API and `UseItems` never verifies that the target NPC frame
(Merchant, Bank, or Guild Bank) is still open:

1. Closing the merchant or bank mid-batch causes the next `0.05s` timer firing
   of `C.Container.UseContainerItem(bag, slot, nil, tag.type)` to **use,
   consume, or equip** items in the player's bags instead of selling or
   depositing them.
2. If a Guild Bank tab is full, the player lacks deposit permission, or an item
   cannot be deposited (and therefore remains unlocked), `UseItems` loops every
   `0.05s` indefinitely.
3. In [main/features/automation.lua](../main/features/automation.lua#L38),
   `self:ContinueOn('GUILDBANKBAGSLOTS_CHANGED', 'Run', 35)` uses
   `WildAddon-1.1`'s one-shot listener without checking whether the Guild Bank
   frame is still open when the event fires. Closing the Guild Bank before
   `GUILDBANKBAGSLOTS_CHANGED` arrives leaves a dangling listener that triggers
   `UseItems(35)` on the next guild bank change event, consuming or equipping
   tagged items in the player's bags.

#### Steps to Reproduce

1. **Merchant/Bank batch close:** Disable `Safe Sell` on tag `5` (Merchant), tag
   15+ consumable or equippable items with `5`, open a vendor, click **Sell
   Junk**, and immediately close the merchant window (`Esc`) within 50 ms.
   - **Actual:** After the vendor closes, the delayed `UseItems` timer calls
     `UseContainerItem` on remaining items, equipping or consuming them.
   - **Expected:** `UseItems` aborts immediately when the vendor frame is not
     open.
2. **Infinite Guild Bank loop:** Enable Guild Bank (`35`) with at least one
   tagged item that cannot be deposited (for example, soulbound or full tab).
   Open the Guild Bank and click deposit.
   - **Actual:** `UseItems(35)` reschedules itself every `0.05s` forever.
   - **Expected:** Stop retrying when no progress is made (or when the frame
     closes).
3. **Dangling Guild Bank listener:** Enable auto-deposit on tag `35` and tag a
   consumable/equippable item with `35`. Open the Guild Bank and close it before
   `GUILDBANKBAGSLOTS_CHANGED` fires, then trigger `GUILDBANKBAGSLOTS_CHANGED`.
   - **Actual:** `Automation:Run(35)` executes while the Guild Bank is closed
     and calls `UseContainerItem` on the tagged item.
   - **Expected:** Abort unless the Guild Bank interaction is still active.

---

### C-3: `Spotlight` misattributes non-bag `ItemButton`s, crashes on nil parents, and leaks references

- **Location:**
  [main/features/spotlight.lua](../main/features/spotlight.lua#L17-L84)
  (`Spotlight:OnLoad`, `Spotlight:UpdateButton`, `Spotlight:GetItem`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

`Spotlight:OnLoad` post-hooks `ItemButtonMixin.SetItemButtonQuality` (or global
`SetItemButtonQuality`), which Blizzard calls for **every** `ItemButton` in the
UI (Auction House, Black Market AH, Encounter Journal, Delves rewards, Boss
Banner toasts, Equipment Flyout, Merchant, etc.).

1. In `Spotlight:GetItem(button)`, when `button.GetItemLocation` is missing or
   returns `nil`, it falls back to:

   ```lua
   ItemLocation:CreateFromBagAndSlot(button:GetParent():GetID(), button:GetID())
   ```

   If `button:GetParent()` is `nil`, this throws a Lua error. For any non-bag
   button whose parent has the default frame ID `0` (`BACKPACK_CONTAINER`), this
   reads whatever item happens to sit in Backpack slot `button:GetID()` and
   stamps that backpack item's Scrap2 icon and glow onto an unrelated UI frame.

2. `self.Buttons[button] = icon` stores strong references to every pooled
   `ItemButton` created during the session and iterates all of them (including
   hidden/released widgets) on every `LIST_CHANGED` and `TAGS_CHANGED` signal.
3. For untagged items (tag `0`), neither `tag.icon` nor `tag.atlas` exists, so
   line 35 calls `icon:SetAtlas(nil)` (the same pattern appears in
   [main/features/picker.lua](../main/features/picker.lua#L37)). `SetAtlas`
   expects a non-nil `textureAtlas` string.
4. Line 61 unconditionally calls `button.JunkIcon:SetAlpha(0)`, hiding
   Blizzard's junk coin overlay even when tag `5` (Merchant) is disabled or
   `tag.stamp` is `false`.

#### Steps to Reproduce

1. Put a tagged junk item (tag `5`) in Backpack slot `1` (`bag = 0, slot = 1`).
2. Open a non-bag UI that uses `SetItemButtonQuality` on a button without
   `GetItemLocation` (for example, Auction House search results, Encounter
   Journal loot, or Delves reward picker) where the button's ID is `1` and its
   parent's ID is `0`.
   - **Actual:** The unrelated UI button receives the Scrap2 coin icon and glow
     from Backpack slot `1`; `SetAtlas(nil)` is called on untagged buttons; and
     Blizzard's `JunkIcon` is hidden even when tag `5` is disabled.
   - **Expected:** `Spotlight` only decorates container/bag buttons, skips
     `SetAtlas(nil)` for tag `0`, uses weak references or scopes updates to
     visible bag buttons, and respects tag `5` enabled/`stamp` state before
     hiding `JunkIcon`.

---

## High

### H-1: Broken `libs/ItemSearch-1.3` submodule pin

- **Location:** `.gitmodules` / Git index commit for `libs/ItemSearch-1.3`
- **Affected Client Flavors:** All (repository checkout and CI/packaging)

#### Summary and Root Cause

The repository pins `libs/ItemSearch-1.3` to commit
`f2386a87479000778ef51fb149cc84ea4d629917`, which no longer exists on
`https://github.com/Jaliborc/ItemSearch-1.3`. Running
`git submodule update --init --recursive` exits with status `128` mid-run,
leaving `libs/ItemSearch-1.3` and the 7 subsequent submodules (`MutexDelay-1.0`,
`Poncho-2.0`, `SecureTabs-2.0`, `StaleCheck-1.0`, `Sushi-3.3`, `Unfit-1.0`,
`WildAddon-1.1`) with empty working trees.

#### Steps to Reproduce

1. Perform a fresh clone of the repository.
2. Run `git submodule update --init --recursive`.
   - **Actual:** Exits with code `128` and error
     `fatal: remote error: upload-pack: not our ref f2386a87479000778ef51fb149cc84ea4d629917`.
     Eight submodule directories under `libs/` remain empty.
   - **Expected:** All 11 submodules check out cleanly at valid remote commits.

---

### H-2: Wrong `incompatible` tag IDs in Item Filters allow invalid assignments

- **Location:** [window/menus.lua](../window/menus.lua#L148-L180)
  (`Menus:ItemFilters`),
  [main/api/settings.lua](../main/api/settings.lua#L13-L29) (`Sets.BaseTags`),
  [main/api/settings.lua](../main/api/settings.lua#L55) (`Sets.Defaults`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

Current base tag IDs are: `5` (Merchant), `10` (Disenchant), `15` (Auctions),
`20` (Mail), `25` (Character Bank), `30` (Warband Bank), and `35` (Guild Bank).
Git history shows the `incompatible` exclusion lists in `Menus:ItemFilters` were
not updated when tag IDs were renumbered to multiples of 5 and `15`/`20` were
added:

| Filter          | Current Exclusion | Actual Invalid Targets                                        | Should Exclude     |
| :-------------- | :---------------- | :------------------------------------------------------------ | :----------------- |
| `soulboundGear` | `{25, 30}`        | Excludes Character Bank (`25`); allows `15`, `20`, `35`       | `{15, 20, 30, 35}` |
| `unusable`      | `{25, 30}`        | Excludes Character Bank (`25`); allows `15`, `20`, `35`       | `{15, 20, 30, 35}` |
| `warboundGear`  | `{30}`            | Excludes Warband Bank (`30`); allows `15`, `20`, `35`         | `{15, 20, 35}`     |
| `warbound`      | `{10, 30}`        | Excludes default Warband Bank (`30`); allows `15`, `20`, `35` | `{10, 15, 20, 35}` |

#### Steps to Reproduce

1. Open the Scrap2 window (`/scrap`) and click **Item Filters**.
2. Inspect the tag switcher icons for **Equipment -> Low Level -> Soulbound**,
   **Unusable**, **Low Level -> Warbound** (Retail), and **Other -> Warbound**
   (Retail).
   - **Actual:** Soulbound/Unusable offer Auctions (`15`), Mail (`20`), and
     Guild Bank (`35`) while hiding Character Bank (`25`). Warbound hides its
     own default tag `30` (`Sets.Defaults.warbound = 30`).
   - **Expected:** Exclusion arrays match the invalid destinations for each
     binding type.

---

### H-3: Auto-repair runs at non-repair vendors and calls deprecated `GetGuildInfoText()` unguarded

- **Location:**
  [main/features/automation.lua](../main/features/automation.lua#L58-L70)
  (`Automation:Repair`)
- **Affected Client Flavors:** All (deprecation specifically in Retail Midnight)

#### Summary and Root Cause

```lua
function Automation:Repair()
	local cost = GetRepairAllCost()
	local merchant = Scrap2.Tags[5]
	if cost > 0 and Scrap2.Filters[5] and merchant.repair then
		local allowance = GetGuildBankWithdrawMoney() or -1
		local canGuild = CanGuildBankRepair and CanGuildBankRepair() and not GetGuildInfoText():find('%[noautorepair%]')
```

1. `Repair()` never checks `CanMerchantRepair()` or the second return value
   (`canRepair`) from `GetRepairAllCost()`. Opening any non-repair vendor with
   damaged gear invokes `RepairAllItems(useGuild)` and falsely prints
   `"You repaired your armor for ..."` in chat.
2. `GetGuildInfoText()` is deprecated in Retail Midnight (only exposed via
   `Blizzard_DeprecatedGuildScript`). Its replacement `C_GuildInfo.GetInfoText`
   is available across Retail, MoP Classic, Classic Era, and WoW Forever.
3. Calling `:find(...)` directly on `GetGuildInfoText()` crashes with
   `attempt to index a nil value` if guild info has not loaded yet.

#### Steps to Reproduce

1. Enable **Auto Repair** on tag `5`.
2. Damage equipped gear so `GetRepairAllCost() > 0`.
3. Open a vendor that cannot repair items (for example, a reagent vendor where
   `CanMerchantRepair()` is `false`).
   - **Actual:** `RepairAllItems` is called and chat prints a false repair
     confirmation message. If in a guild with unloaded guild info, `:find`
     throws a `nil` index error.
   - **Expected:** Return early unless `CanMerchantRepair()` and `canRepair` are
     true, and use `(C.GuildInfo.GetInfoText() or ''):find('%[noautorepair%]')`.

---

### H-4: Classic non-repair merchant button drops `x, y` offset due to missing LHS variables

- **Location:** [main/features/buttons.lua](../main/features/buttons.lua#L89)
  (`Buttons:OnLoad`)
- **Affected Client Flavors:** Classic Era, TBC, Wrath, Cataclysm, MoP Classic

#### Summary and Root Cause

```lua
else
	scale = 1.1, -17,0.5
end

button:SetScale(scale)
button:SetPoint('RIGHT', anchor, 'LEFT', x,y)
```

Because `x, y` are omitted on the left-hand side of line 89, `-17` and `0.5` are
discarded and `x, y` remain `nil`, anchoring the Scrap button at `(0, 0)`
instead of `(-17, 0.5)`.

#### Steps to Reproduce

1. On a Classic client without `MerchantSellAllJunkButton`, open a vendor where
   `CanMerchantRepair()` returns `false`.
   - **Actual:** `button:SetPoint('RIGHT', anchor, 'LEFT', nil, nil)` places the
     button flush against `MerchantBuyBackItem` with `(0, 0)` offset.
   - **Expected:** `scale, x, y = 1.1, -17, 0.5` anchors the button at
     `(-17, 0.5)`.

---

### H-5: `BankPanel.AutoDepositFrame:SetEnabled` is overwritten directly and duplicates button setup

- **Location:**
  [main/features/buttons.lua](../main/features/buttons.lua#L18-L26),
  [main/features/buttons.lua](../main/features/buttons.lua#L107-L119)
  (`Buttons:Setup`)
- **Affected Client Flavors:** Retail (Midnight), WoW Forever (clients with
  `BankPanel.AutoDepositFrame`)

#### Summary and Root Cause

1. Scrap2 replaces `BankPanel.AutoDepositFrame.SetEnabled` directly instead of
   using `hooksecurefunc`, tainting the Blizzard bank panel and ignoring the
   `enable` parameter (forcing `self.DepositButton:Show()` even when a tab is
   locked or does not support auto-deposit).
2. The replacement calls `Buttons:Setup(self.DepositButton, ...)` on **every**
   `SetEnabled` invocation (every bank open and tab switch). `Buttons:Setup`
   unconditionally calls `tinsert(self.buttons, button)`, accumulating duplicate
   references to the same `DepositButton` and multiplying `PreviewItems` bag
   scans and `OnEnter` updates on every `BAG_UPDATE_DELAYED`.

#### Steps to Reproduce

1. On Retail, open the Bank and switch between Character Bank and Warband Bank
   tabs 10 times.
2. Inspect `#Scrap2.Buttons.buttons`.
   - **Actual:** `#Scrap2.Buttons.buttons` grows by 1 on every `SetEnabled`
     call, and `DepositButton` remains shown even when `SetEnabled(false)` is
     called.
   - **Expected:** Hook via `hooksecurefunc`, respect the `enable` argument, and
     register `self.DepositButton` in `self.buttons` only once.

---

### H-6: Low-level consumable filter compares `itemLevel` instead of required level (`itemMinLevel`)

- **Location:** [main/api/classifier.lua](../main/api/classifier.lua#L31),
  [main/api/classifier.lua](../main/api/classifier.lua#L50),
  [main/api/classifier.lua](../main/api/classifier.lua#L148-L150)
  (`Classifier:IsLowConsumable`)
- **Affected Client Flavors:** All (especially Retail)

#### Summary and Root Cause

`Classifier:Run` captures the 4th return of `C.Item.GetItemInfo` (`itemLevel`)
and overwrites it with `C.Item.GetCurrentItemLevel(location)`, skipping the 5th
return (`itemMinLevel`). `Classifier:IsLowConsumable(level)` then checks:

```lua
return level > 1 and level < UnitLevel('player') * Scrap2.Filters.iLvl
```

This contradicts `L.ConsumableThresholdTip` ("Controls how low an item
requirement needs to be considered low-level. For example, a 50% means the item
needs to be half your character level."). On Retail, consumable item levels
scale far above character level, causing inaccurate classification.

#### Steps to Reproduce

1. Set `Scrap2Character.consumables = 5` and `Scrap2Character.iLvl = 0.9`.
2. Hold a consumable whose required level (`itemMinLevel`) is much lower than
   `UnitLevel('player') * 0.9` but whose `itemLevel` is higher than
   `UnitLevel('player') * 0.9`.
   - **Actual:** Not flagged as low-level because `itemLevel` is compared to
     `UnitLevel('player')`.
   - **Expected:** Compare the 5th return value (`itemMinLevel`) against
     `UnitLevel('player') * Scrap2.Filters.iLvl`.

---

### H-7: Ranged weapons and 1H weapons (with 2H equipped) are missed by `IsLowEquip`

- **Location:** [main/api/classifier.lua](../main/api/classifier.lua#L20-L23)
  (`ACTUAL_SLOTS`),
  [main/api/classifier.lua](../main/api/classifier.lua#L115-L146)
  (`Classifier:IsLowEquip`, `Classifier:IsBelowEquipped`)
- **Affected Client Flavors:** MoP Classic, Cataclysm/later progression, Retail
  (Midnight), WoW Forever

#### Summary and Root Cause

1. `ACTUAL_SLOTS` maps `RANGEDRIGHT`, `THROWN`, and `RELIC` to `'RANGED'`, and
   `INVTYPE_RANGED` maps to `'RANGED'`. `INVSLOT_RANGED` (18) has been unused
   since Mists of Pandaria; bows, guns, crossbows, and wands equip in
   `INVSLOT_MAINHAND` (16). Because slot 18 is always empty,
   `IsBelowEquipped('RANGED', level)` returns `nil`, so low-level ranged weapons
   are never classified.
2. When a player has a 2H weapon equipped (`INVSLOT_MAINHAND` occupied,
   `INVSLOT_OFFHAND` empty), `IsLowEquip('INVTYPE_WEAPON', level)` sets
   `double = nil` and evaluates `IsBelowEquipped('OFFHAND', level, nil)`, which
   returns `nil` because the off-hand slot is empty. Low-level 1H weapons are
   therefore never flagged while wielding a 2H weapon.

#### Steps to Reproduce

1. Equip a high-level 2H weapon (or ranged weapon in main-hand on Retail/MoP).
2. Place a low-level 1H weapon and a low-level bow/gun/wand in your bags with
   `Scrap2Character.soulboundGear = 5` and `Scrap2Character.gearLvl = 0.9`.
   - **Actual:** `Classifier:IsLowEquip` returns `nil` for both items.
   - **Expected:** Both items are evaluated against the equipped main-hand
     weapon item level.

---

## Medium

### M-1: `MutexDelay-1.0` silently drops `OnSearchChanged`'s `resetScroll` and shorter delay

- **Location:** [window/frame.lua](../window/frame.lua#L142-L151)
  (`Frame:OnItemData`, `Frame.OnSearchChanged`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

`MutexDelay:Delay(time, method, ...)` ignores any subsequent call for the same
`method` while a timer is already pending, preserving the first call's `time`
and arguments (`libs/MutexDelay-1.0/MutexDelay-1.0.lua`, lines 32–44).

1. When `ITEM_DATA_LOAD_RESULT` fires, `Frame:OnItemData` calls
   `self:Delay(0.5, 'UpdateItems')` with `resetScroll = nil`.
2. If the user types in `SearchBox` during that `0.5s` window,
   `Frame.OnSearchChanged` calls `Frame:Delay(0.1, 'UpdateItems', true)`.
   Because `'UpdateItems'` already has a pending timer, the `0.1s` delay and
   `resetScroll = true` argument are silently dropped.
3. Because `MutexDelay-1.0` provides no cancel method, closing the window
   (`Frame:OnHide`) does not cancel a pending `UpdateItems` timer either.

#### Steps to Reproduce

1. Open the Scrap2 window on a tag containing many uncached items, scroll down
   in `ItemsBox`.
2. While `ITEM_DATA_LOAD_RESULT` events are firing (triggering
   `self:Delay(0.5, 'UpdateItems')`), immediately type a filter term in
   `SearchBox`.
   - **Actual:** `UpdateItems` waits for the `0.5s` timer and runs with
     `resetScroll = nil`, leaving the scroll bar scrolled down instead of
     resetting to the top.
   - **Expected:** Search updates promptly and resets the scroll position to the
     top.

---

### M-2: `Scrap2:UseItems` retries collide across tags in `MutexDelay-1.0`

- **Location:** [main/main.lua](../main/main.lua#L114) (`Scrap2:UseItems`),
  [main/features/automation.lua](../main/features/automation.lua#L27-L34)
  (`Automation:BANKFRAME_OPENED`)
- **Affected Client Flavors:** Retail (Midnight), WoW Forever

#### Summary and Root Cause

`Scrap2:UseItems` calls `self:Delay(0.05, 'UseItems', tag.id, stats)`. Because
`MutexDelay-1.0` keys timers solely by method name (`'UseItems'`), if one tag
already has a pending retry timer and a second tag calls `UseItems` (for
example, `BANKFRAME_OPENED` running tag `25` and tag `30` back-to-back if either
tag has a capped limit), the second tag's retry is silently dropped.

#### Steps to Reproduce

1. Give tags `25` and `30` a finite `limit` (for example, `1`) and enable
   auto-deposit on both with 2+ tagged items per tag.
2. Open the bank to trigger `BANKFRAME_OPENED`.
   - **Actual:** Only the first tag's delayed `UseItems` retry executes; the
     second tag stalls after its first batch.
   - **Expected:** Each tag's batch retry is scheduled independently (or
     queued).

---

### M-3: Missing `InCombatLockdown()` guards on UI panel calls and `Frame:Toggle` re-show bug

- **Location:**
  [main/features/merchantTab.lua](../main/features/merchantTab.lua#L10-L26),
  [window/frame.lua](../window/frame.lua#L106-L116) (`Frame:Toggle`),
  [config/options.lua](../config/options.lua#L25),
  [config/options.lua](../config/options.lua#L30),
  [config/welcome.lua](../config/welcome.lua#L53-L56) (`Welcome:ShowWindow`),
  [main/main.lua](../main/main.lua#L39-L45) (`Scrap2:ToggleWindow`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

1. `ShowUIPanel`, `HideUIPanel`, `UpdateUIPanelPositions`, and
   `MerchantFrame:SetSize` are called without `InCombatLockdown()` checks in
   `merchantTab.lua`, `frame.lua`, `config/options.lua`, and
   `config/welcome.lua`.
2. In `Frame:Toggle()` ([window/frame.lua](../window/frame.lua#L108-L115)),
   `self:Anchor(self.Container)` is called **after** the `if/else` block and
   unconditionally calls `self:Show()`, so closing the panel calls
   `HideUIPanel(self.Container)` and immediately sets `Scrap2.Frame` visible
   again.
3. `Scrap2:ToggleWindow()` ([main/main.lua](../main/main.lua#L39-L45)) only
   calls `self.MerchantTab:Select()` when `MerchantFrame:IsShown()`, so typing
   `/scrap` or pressing the toggle keybind a second time while at a merchant
   cannot close/deselect the Scrap2 tab.

#### Steps to Reproduce

1. **Combat taint:** Enter combat, then run `/scrap` or click the **Window**
   button in Settings / Welcome page 2.
   - **Actual:** Protected UI panel calls run during combat lockdown.
   - **Expected:** Guard UI panel layout mutations with `InCombatLockdown()`.
2. **Re-show on hide:** Open `/scrap`, then run `/scrap` again to close it, and
   inspect `Scrap2.Frame:IsShown()`.
   - **Actual:** `Frame:Toggle()` runs `self:Anchor(self.Container)` ->
     `self:Show()` after hiding `self.Container`.
   - **Expected:** Only anchor/show on the open branch.
3. **Merchant toggle:** Open a vendor and run `/scrap` twice.
   - **Actual:** First call selects the Scrap2 tab; second call leaves it
     selected.
   - **Expected:** Toggle back to the native merchant tab (or document one-way
     behavior).

---

### M-4: `MerchantTab:OnSelect` leaves Merchant blank if `Scrap_Window` fails to load

- **Location:**
  [main/features/merchantTab.lua](../main/features/merchantTab.lua#L10-L26)
- **Affected Client Flavors:** All

#### Summary and Root Cause

`SecureTabs-2.0` (`libs/SecureTabs-2.0/SecureTabs-2.0.lua`, lines 80–139) runs
`tab.OnSelect` and then unconditionally selects the tab visually and hides the
active native merchant tab's active texture via `cover:SetShown(selection)`.
When `Scrap2:LoadWindow()` returns `nil` (for example, `Scrap_Window` is
disabled or missing), `MerchantTab:OnSelect()` does nothing while
`SecureTabs-2.0` still marks the tab selected and covers the active tab. In
addition, `OnSelect` hardcodes frame levels `600` and `610` instead of deriving
from `MerchantFrame:GetFrameLevel()`, and `OnDeselect` unconditionally restores
the startup `W, H` captured at load time.

#### Steps to Reproduce

1. Disable `Scrap_Window` in the AddOns list.
2. Log in, open a merchant, and click the **Scrap2** tab.
   - **Actual:** An error prints to chat, the Scrap2 tab appears selected, and
     the native merchant tab is covered over with no Scrap2 frame displayed.
   - **Expected:** Check window availability before adding the tab (or restore
     the previous native tab selection when `LoadWindow()` fails).

---

### M-5: Uncached `Scrap2:GetItemName()` returns `nil` and crashes callers in `format()`

- **Location:** [main/main.lua](../main/main.lua#L57),
  [main/main.lua](../main/main.lua#L175-L181) (`Scrap2:GetItemName`),
  [main/features/buttons.lua](../main/features/buttons.lua#L157),
  [window/frame.lua](../window/frame.lua#L172)
- **Affected Client Flavors:** All

#### Summary and Root Cause

If `C.Item.GetItemInfo(id)` returns `nil` (item not yet cached),
`Scrap2:GetItemName(id, size)` implicitly returns `nil`. Multiple callers pass
that result directly into `string.format('%s ...', ...)` without a fallback (for
example, `L.TagItem:format(self:GetItemName(id, 14), ...)`), raising
`bad argument #2 to 'format' (string expected, got nil)`.

#### Steps to Reproduce

1. Call `/run Scrap2:SetTag(999999, 5)` (or drag/hover an uncached item ID).
   - **Actual:** Lua error in `format`: string expected, got nil.
   - **Expected:** Return a safe fallback string (such as `tostring(id)` or
     `RETRIEVING_ITEM_INFO`) or guard the `format` call.

---

### M-6: `PreviewItems(5)` counts `hasNoValue` items that `UseItems(5)` skips

- **Location:** [main/main.lua](../main/main.lua#L107) (`Scrap2:UseItems`),
  [main/main.lua](../main/main.lua#L133-L146) (`Scrap2:PreviewItems`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

`UseItems(5)` skips items where `item.hasNoValue` is true
(`and (not item.hasNoValue or tag.id ~= 5)`), whereas `PreviewItems(5)` counts
every item returned by `IterateInventory(5)`. Consequently, the Sell Junk button
stays lit and lists unsellable items in its tooltip while clicking it sells
nothing. Separately, line 141 adds `item.stackCount` without `or 1` (unlike line
140).

#### Steps to Reproduce

1. Tag an item with no vendor value (`hasNoValue == true`) as Merchant (`5`).
2. Open a vendor and hover/click the Sell Junk button.
   - **Actual:** Button appears active and counts the item in tooltip totals,
     but clicking sells nothing.
   - **Expected:** Exclude `item.hasNoValue` items in `PreviewItems(5)` (or via
     a shared check with `UseItems(5)`), and use `(item.stackCount or 1)` on
     line 141.

---

### M-7: `L.SoldJunk` passes tag markup instead of stack count to `|4stack:stacks;`

- **Location:** [main/localization/en.lua](../main/localization/en.lua#L15),
  [main/main.lua](../main/main.lua#L128) (`Scrap2:PrintDifference`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

```lua
-- main/localization/en.lua
L.SoldJunk = 'You sold your %s |4stack:stacks; for %s'

-- main/main.lua
self:Print('MONEY', L.SoldJunk:format(markup, GetMoneyString(before.price - after.price, true)))
```

`markup` contains `|A:...:14:14|a` or `|T...:14:14|t` rather than the numeric
`stacks` count, so WoW's pluralizer always sees `14` (plural) and prints
`"You sold your [icon] Merchant stacks for ..."` even when selling 1 stack.

#### Steps to Reproduce

1. Tag exactly 1 sellable item stack with Merchant (`5`) and sell it at a
   vendor.
   - **Actual:** Chat prints `You sold your [coin] Merchant stacks for ...` with
     no stack count and incorrect pluralization.
   - **Expected:** Pass `stacks` before `|4stack:stacks;` and update the format
     string across all locales (matching `L.Banked`).

---

### M-8: `Sets:IsPlayerEnchanter()` stops at `nil`, `tag:enabled()` passes `tag`, and dynamic updates emit no signal

- **Location:** [main/api/settings.lua](../main/api/settings.lua#L28),
  [main/api/settings.lua](../main/api/settings.lua#L76-L80),
  [main/api/settings.lua](../main/api/settings.lua#L112-L119)
  (`Sets:IsPlayerEnchanter`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

1. `for i, profession in ipairs{ GetProfessions() } do` terminates at the first
   `nil`. If profession slot 1 is empty and Enchanting is in slot 2, Enchanting
   is missed.
2. Line 77 executes `tag:enabled()`, passing the `tag` table as argument #1 to
   `C.GuildInfo.IsGuildOfficer` (a 0-argument API).
3. When `SKILL_LINES_CHANGED` or `PLAYER_GUILD_UPDATE` fires, `updater()`
   updates `self.Defaults[tag.id]` without calling
   `self:SendSignal('TAGS_CHANGED')`, so an already-open Scrap2 window or
   Spotlight does not refresh.

#### Steps to Reproduce

1. **Profession slot:** Have no primary profession in slot 1 and Enchanting in
   slot 2. Reload UI.
   - **Actual:** `Sets:IsPlayerEnchanter()` returns `nil`; Disenchant tag (`10`)
     defaults to disabled.
   - **Expected:** Iterate with `for i = 1, 2 do` (or `select`) so slot 2 is
     checked even when slot 1 is `nil`.
2. **Extra arg:** Use `tag.enabled()` instead of `tag:enabled()` when invoking
   `C.GuildInfo.IsGuildOfficer`.
3. **Refresh:** Open `/scrap`, learn Enchanting or change guild officer rank.
   - **Actual:** Open UI does not refresh until another event fires.
   - **Expected:** Emit `TAGS_CHANGED` when `updater()` changes a default value.

---

### M-9: Unthrottled `Frame.OnUpdate` allocates every frame and leaves tooltip stuck

- **Location:** [window/frame.lua](../window/frame.lua#L164-L179)
  (`Frame.OnUpdate`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

`Frame.OnUpdate` runs every frame while the Scrap2 window is visible:

1. Calls `LibStub('AceLocale-3.0'):GetLocale('Scrap2')` on every frame instead
   of caching it at file scope.
2. Allocates a new closure in
   `Frame.ItemsBox:ForEachFrame(function(button) ... end)` whenever `hasItem`
   toggles.
3. Never calls `GameTooltip:Hide()` when dragging an item off `ItemsBox` without
   dropping it, leaving the `"Set [Item] as [Tag]"` tooltip stuck on screen.
4. Displays plain `Scrap2.Tags[Frame.activeTag].name` instead of
   `Scrap2:GetTagName(Frame.activeTag, 14)`.

#### Steps to Reproduce

1. Open `/scrap`, pick up an item onto the cursor, drag it over `ItemsBox` so
   the tooltip appears, then move the cursor away from `ItemsBox` without
   releasing the item.
   - **Actual:** The `"Set [Item] as [Tag]"` tooltip remains visible.
   - **Expected:** Hide the tooltip when `hasItem` transitions to `false`, cache
     the locale table outside `OnUpdate`, and guard against `nil` from
     `GetItemName`.

---

### M-10: `Buttons:UpdateAll()` re-plays hover sound on every bag update

- **Location:**
  [main/features/buttons.lua](../main/features/buttons.lua#L121-L132)
  (`Buttons:UpdateAll`),
  [main/features/buttons.lua](../main/features/buttons.lua#L173)
  (`Buttons:OnEnter`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

`Buttons:UpdateAll()` calls `Buttons.OnEnter(button)` whenever the cursor is
over a visible Scrap2 button during `BAG_UPDATE_DELAYED` or `LIST_CHANGED`.
Because `Buttons:OnEnter()` ends with `PlaySound(286132)`, holding the cursor
over **Sell Junk** or a bank deposit button during a batch sale/deposit replays
the hover sound repeatedly.

#### Steps to Reproduce

1. Open a vendor with multiple junk stacks and hover over **Sell Junk**.
2. Click **Sell Junk** and keep the cursor over the button until selling stops.
   - **Actual:** Sound `286132` replays on every `BAG_UPDATE_DELAYED` tick.
   - **Expected:** Separate tooltip refresh from the `PlaySound` call so sound
     only plays on genuine mouse enter.

---

### M-11: `newList` popup skips trimming and allows Enter to overwrite existing lists

- **Location:** [window/menus.lua](../window/menus.lua#L131-L138) (`newList`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

1. `CanAccept` trims `name` (`strtrim(name or '') ~= ''`) but checks
   `not Scrap2Account.lists[name]` without trimming, and `OnAccept` writes
   `Scrap2Account.lists[name]` untrimmed. Entering `" Farm "` creates a list
   with leading/trailing whitespace.
2. `OnAccept` does not re-check that the trimmed name is non-empty and does not
   already exist. When `Sushi.Popup` calls `Accept()` on Enter key press, it
   invokes `OnAccept` directly, allowing the user to silently overwrite an
   existing list (such as `Default`) or create an empty-string list key `""`.
3. In [window/menus.lua](../window/menus.lua#L257-L262), deleting a non-current
   list executes `lists[name] = nil` without checking if the user switched to
   `name` while the confirmation popup was open.

#### Steps to Reproduce

1. Open `/scrap` -> **Profiles** -> **New List** -> **Start Fresh**.
2. Type `Default` (an existing list name) and press **Enter** (not the OK
   button).
   - **Actual:** `OnAccept` executes and overwrites
     `Scrap2Account.lists.Default` with an empty list.
   - **Expected:** Trim and re-validate `name` inside `OnAccept` before writing.

---

### M-12: `EditPopup` allows empty tag names, re-enables disabled tags, and mishandles missing icons

- **Location:** [window/editPopup.lua](../window/editPopup.lua#L22-L41)
  (`Popup:Display`, `Popup:OkayButton_OnClick`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

1. `OkayButton_OnClick` saves `self.BorderBox.IconSelectorEditBox:GetText()`
   with no empty/whitespace check, allowing blank tag names.
2. `OkayButton_OnClick` calls `self:SaveTag(self.tag.id, self.tag, true)`,
   unconditionally re-enabling a custom tag even if the user only edited a
   disabled tag's name or icon.
3. `tIndexOf(Scrap2.IconChoices, icon)` returns `nil` if a custom tag's saved
   atlas does not exist on the current client flavor, and passes `nil` to
   `IconSelector:SetSelectedIndex(...)`.

#### Steps to Reproduce

1. Create a custom tag, disable it via right-click -> **Enabled**.
2. Right-click it -> **Edit**, change its name (or clear it to `""`), and click
   **Okay**.
   - **Actual:** Tag is saved even when blank and is silently re-enabled.
   - **Expected:** Reject blank/whitespace-only names, preserve
     `Scrap2.Filters[self.tag.id]` when editing an existing tag, and guard a
     `nil` index before calling `SetSelectedIndex`.

---

### M-13: `Welcome:ShowWindow` risks `nil` arithmetic and lacks combat lockdown guard

- **Location:** [config/welcome.lua](../config/welcome.lua#L53-L64)
  (`Welcome:ShowWindow`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

`Welcome:ShowWindow(page)` calls `Scrap2:ToggleWindow()` if `Scrap2.Frame` is
not visible, then immediately computes:

```lua
local space = UIParent:GetWidth() - Scrap2.Frame:GetRight()
local flip = space < page.frame:GetWidth() + 46 and Scrap2.Frame:GetLeft() > space
```

If `Scrap2.Frame` could not be opened (for example, in combat lockdown or when
anchored unexpectedly), `GetRight()` or `GetLeft()` can return `nil` and raise
an arithmetic error.

#### Steps to Reproduce

1. Open the Welcome screen (`/run Scrap2.Welcome:Open()`) and click **Next** to
   go to page 2 while in combat or when `Scrap2.Frame` fails to obtain valid
   bounds.
   - **Actual:** Calls `ToggleWindow()` without checking `InCombatLockdown()`
     and does not guard `GetRight()`/`GetLeft()` against `nil`.
   - **Expected:** Guard both `InCombatLockdown()` and `nil` frame bounds.

---

### M-14: Missing English source keys in `config` and `window` locales

- **Location:** [config/localization/en.lua](../config/localization/en.lua),
  [window/localization/en.lua](../window/localization/en.lua)
- **Affected Client Flavors:** All (enUS / fallback)

#### Summary and Root Cause

All 9 non-English localization files define these keys, but they are missing
from the English source tables (currently working in English only by accident
via `AceLocale-3.0`'s `silent = true` key-name echo fallback):

- `config/localization/en.lua`: `Monthly`, `Patrons`, `Window`
- `window/localization/en.lua`: `Glow`, `Profiles`

#### Steps to Reproduce

1. Inspect `config/localization/en.lua` and `window/localization/en.lua` against
   any other locale file (such as `de.lua`).
   - **Actual:** Those 5 keys are absent from `en.lua`.
   - **Expected:** Define all 5 keys explicitly in the English default locale.

---

### M-15: `DeleteTag` only clears filter references on the current character

- **Location:** [window/menus.lua](../window/menus.lua#L218-L221)
  (`Menus:TagOptions`)
- **Affected Client Flavors:** All

#### Summary and Root Cause

When deleting a custom tag, `Menus:TagOptions` removes the tag ID from every
list in `Scrap2Account.lists`, but only clears `Scrap2.Filters` (the current
character's `Scrap2Character`). Any alt whose `Scrap2Character` still points a
filter at that deleted ID retains a dangling ID (silently treated as disabled
until changed manually).

#### Steps to Reproduce

1. On Character A, create custom tag `1000` and assign **Unusable** to `1000`.
2. Switch to Character B (using the same account tags), assign **Unusable** to
   `1000`, and delete custom tag `1000`.
3. Log back into Character A and check `Scrap2Character.unusable`.
   - **Actual:** Still `1000` (dangling reference to deleted tag).
   - **Expected:** Document the per-character limitation or handle cleanup on
     load in `Settings:OnLoad()`.

---

## Low

### L-1: Backslashes in `Scrap.toc` and `libs/*.xml` break macOS clients

- **Location:** [Scrap.toc](../Scrap.toc#L15-L16),
  [libs/main.xml](../libs/main.xml), [libs/config.xml](../libs/config.xml),
  [libs/window.xml](../libs/window.xml)
- **Affected Client Flavors:** macOS (all flavors)

#### Summary and Root Cause

`wow_toc_validate` warns that `libs\main.xml` and `main\main.xml` use
backslashes, which work on Windows but fail on macOS. `libs/*.xml` files also
use backslashes in `<Script>` and `<Include>` paths.

#### Steps to Reproduce

1. Run `wow_toc_validate` on the repository root.
   - **Actual:** 2 warnings for backslash paths in `Scrap.toc`.
   - **Expected:** Use forward slashes (`libs/main.xml`, `main/main.xml`, and in
     `libs/*.xml`).

---

### L-2: Case mismatch on `art/Discord.tga` and inconsistent asset path casing

- **Location:** [Scrap.toc](../Scrap.toc#L4),
  [config/options.lua](../config/options.lua#L7),
  [config/options.lua](../config/options.lua#L17),
  [main/api/settings.lua](../main/api/settings.lua#L106),
  [window/window.xml](../window/window.xml#L31)
- **Affected Client Flavors:** All (case-sensitive tooling/filesystems)

#### Summary and Root Cause

The asset on disk is `art/Discord.tga` (capital `D`), referenced as lowercase
`discord` in `Scrap.toc` and `config/options.lua`. Other files mix
`Interface/AddOns/Scrap`, `Interface/Addons/Scrap`, `interface/addons/scrap`,
and `Interface\Addons\Scrap`.

#### Steps to Reproduce

1. Compare `art/Discord.tga` with line 4 of `Scrap.toc` and line 7 of
   `config/options.lua`.
   - **Actual:** Casing differs across files and disk.
   - **Expected:** Normalize all references to `Interface/AddOns/Scrap/...` and
     match `art/Discord.tga` casing (or rename via `git mv`).

---

### L-3: Outdated Wrath Classic Interface version in `Scrap.toc`

- **Location:** [Scrap.toc](../Scrap.toc#L12)
- **Affected Client Flavors:** Wrath Classic / Titan Reforged

#### Summary and Root Cause

`Scrap.toc` lists `30404`, which `wow_toc_validate` reports as behind the
current Wrath Classic / Titan Reforged build (`38002`).

#### Steps to Reproduce

1. Run `wow_toc_validate` on `Scrap.toc`.
   - **Actual:** Info notice that `30404` is behind `38002`.
   - **Expected:** Update the Wrath Interface number to `38002` when targeting
     current Wrath Classic / Titan Reforged.

---

### L-4: Missing `xmlns` on `<Ui>` roots and `hidden="true"` in `Bindings*.xml`

- **Location:** [config/config.xml](../config/config.xml#L1),
  [window/window.xml](../window/window.xml#L1),
  [window/mainline.xml](../window/mainline.xml#L1),
  [window/classic.xml](../window/classic.xml#L1),
  [main/main.xml](../main/main.xml#L1), [Bindings.xml](../Bindings.xml#L29),
  [Bindings_Mainline.xml](../Bindings_Mainline.xml#L29),
  [Bindings_Vanilla.xml](../Bindings_Vanilla.xml#L26),
  [Bindings_Forever.xml](../Bindings_Forever.xml#L29)
- **Affected Client Flavors:** All (XML tooling/XSD validation)

#### Summary and Root Cause

`wow_xml_validate` warns that `<Ui>` roots omit
`xmlns="http://www.blizzard.com/wow/ui/"`, and `Bindings*.xml` use
`hidden="true"` on `SCRAP_TOGGLE` (not defined in the bindings schema, though
Blizzard uses it internally).

#### Steps to Reproduce

1. Run `wow_xml_validate` on the listed XML files.
   - **Actual:** 1 warning per file.
   - **Expected:** Add the Blizzard UI namespace to `<Ui>` roots.

---

### L-5: `PlaySoundFile(0)` on non-Jenkins patron clicks and undocumented numeric sound IDs

- **Location:** [config/options.lua](../config/options.lua#L97-L98),
  [main/features/buttons.lua](../main/features/buttons.lua#L173),
  [window/frame.lua](../window/frame.lua#L161)
- **Affected Client Flavors:** All

#### Summary and Root Cause

`config/options.lua` line 97 runs
`PlaySoundFile(tier.title == 'Jenkins' and 1033758 or 0)`, passing `0` to
`PlaySoundFile` on every non-Jenkins patron click. Numeric sound IDs `286132`,
`286119`, `74702`, `1033758`, and `{1024, 3037, 6820}` lack comments or
`SOUNDKIT` constants.

#### Steps to Reproduce

1. Open Scrap2 Settings and click any Ambassador patron button.
   - **Actual:** Calls `PlaySoundFile(0)`.
   - **Expected:** Guard with
     `if tier.title == 'Jenkins' then PlaySoundFile(1033758) end` and document
     numeric sound IDs.

---

### L-6: Hardcoded `WOW_PROJECT_ID == 18` instead of `WOW_PROJECT_CAMELOT`

- **Location:** [main/main.lua](../main/main.lua#L13)
- **Affected Client Flavors:** WoW Forever (Camelot)

#### Summary and Root Cause

`Scrap2.ON_FOREVER = WOW_PROJECT_ID == 18` hardcodes the numeric ID instead of
`WOW_PROJECT_CAMELOT ~= nil and WOW_PROJECT_ID == WOW_PROJECT_CAMELOT`.

#### Steps to Reproduce

1. Inspect line 13 of `main/main.lua`.
   - **Actual:** Compares against literal `18`.
   - **Expected:** Guard and compare against `WOW_PROJECT_CAMELOT`.

---

### L-7: `MerchantRepairAllButton:SetPoint` called without `ClearAllPoints()`

- **Location:** [main/features/buttons.lua](../main/features/buttons.lua#L83)
- **Affected Client Flavors:** Classic clients without
  `MerchantSellAllJunkButton`

#### Summary and Root Cause

Inside the `MerchantFrame_UpdateRepairButtons` post-hook,
`MerchantRepairAllButton:SetPoint(...)` is called without `ClearAllPoints()`,
which can accumulate conflicting anchor points if Blizzard or another addon sets
a different point.

#### Steps to Reproduce

1. On a Classic client with guild repair available, open a repair vendor.
   - **Actual:** Calls `SetPoint` on `MerchantRepairAllButton` without clearing
     existing points first.
   - **Expected:** Call `MerchantRepairAllButton:ClearAllPoints()` immediately
     before `SetPoint`.

---

### L-8: Redundant `StaleCheck-1.0` embed on `Scrap2` and copy/style inconsistencies

- **Location:** [main/main.lua](../main/main.lua#L10),
  [main/api/settings.lua](../main/api/settings.lua#L3),
  [main/api/settings.lua](../main/api/settings.lua#L6),
  [main/api/classifier.lua](../main/api/classifier.lua#L92-L95),
  [main/features/spotlight.lua](../main/features/spotlight.lua#L35),
  [window/icons.lua](../window/icons.lua#L2-L3),
  [config/localization/en.lua](../config/localization/en.lua#L39),
  [config/options.lua](../config/options.lua#L51-L60)
- **Affected Client Flavors:** All

#### Summary and Root Cause

- `StaleCheck-1.0` is embedded on both `Scrap2` (never invoked) and
  `Scrap2.Settings` (invoked once in `Sets:OnLoad`).
- `main/api/settings.lua` line 3 has typo `Initalization`.
- `config/localization/en.lua` line 39 has grammar typo `"It show tags"`.
- Mixed tabs/spaces appear in `main/api/classifier.lua:92-95`,
  `main/features/spotlight.lua:35`, and `window/icons.lua:2-3`.
- `config/options.lua` passes font names as strings (`'GameFontNormalLarge'`)
  while `config/welcome.lua` passes font objects (`GameFontNormalLarge`).

#### Steps to Reproduce

1. Inspect the listed files and line numbers.
   - **Actual:** Minor inconsistencies across embeds, comments, copy, and
     indentation.
   - **Expected:** Remove unused embed, fix typos, and standardize indentation
     to tabs.

---

### L-9: `Automation:HasInventorySpace` ignores `Scrap2.NUM_BAGS`

- **Location:**
  [main/features/automation.lua](../main/features/automation.lua#L115-L121)
  (`Automation:HasInventorySpace`), [main/main.lua](../main/main.lua#L11)
  (`Scrap2.NUM_BAGS`)
- **Affected Client Flavors:** Retail (Midnight), WoW Forever

#### Summary and Root Cause

`Automation:HasInventorySpace()` loops `BACKPACK_CONTAINER, NUM_BAG_SLOTS`
instead of `Scrap2.NUM_BAGS` (`NUM_TOTAL_EQUIPPED_BAG_SLOTS or NUM_BAG_SLOTS`).
While the reagent bag normally has `family ~= 0` (filtered out by
`family == 0`), the loop bound is inconsistent with the rest of Scrap2.

#### Steps to Reproduce

1. Inspect `Automation:HasInventorySpace()` vs `Scrap2:IterateInventory()`.
   - **Actual:** Uses `NUM_BAG_SLOTS`.
   - **Expected:** Use `Scrap2.NUM_BAGS` for consistency across bag iteration.
