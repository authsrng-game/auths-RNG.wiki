<html><head></head><body><h1>auth's rng - basics</h1>
<p>if finding out yourself isn't enough, here's a complete guide to the core mechanics of auth's rng, including rolling, probability systems, and all the modifiers that affect your luck.</p>
<hr>
<h2>how to roll</h2>
<p>press the <strong>roll button</strong> above the "total rolls: x" counter to roll manually. if you'd rather sit back, enable <strong>auto roll</strong> using the button in the bottom-right corner - it will roll for you continuously.</p>
<p><strong>keyboard shortcuts for rolling:</strong></p>
<ul>
<li><code>space</code> or <code>+</code> - roll</li>
<li><code>w</code> - simulate a click wherever your mouse is hovering</li>
<li><code>a</code> / <code>left arrow</code> - navigate pages left</li>
<li><code>d</code> / <code>right arrow</code> - navigate pages right</li>
</ul>
<hr>
<h2>how the rng system works</h2>
<p>auth's rng uses a <strong>weighted probability system</strong>. each rarity has a base chance (e.g. 1/100), and on every roll the game picks a rarity from a weighted pool. that base chance is then modified by several stacking factors:</p>
<pre><code>effective odds = (base chance) × (luck multiplier) × (pity boost) × (dry run boost) × (daily variance) × (streak bonus)
</code></pre>
<p>the underlying random number generator is a <strong>256-bit xoshiro256ss prng</strong>, seeded at startup.</p>
<blockquote>
<p><strong>example:</strong> a 1/100 rarity with a 2x luck multiplier becomes 1/50 effective odds.</p>
</blockquote>
<hr>
<h2>luck multiplier</h2>
<p>your luck multiplier is a core stat that scales <em>all</em> of your roll odds multiplicatively. it can be increased through:</p>
<ul>
<li>shop upgrades (luck boost)</li>
<li>consuming anomalies</li>
<li>potions</li>
<li>gauntlet rewards</li>
<li>starmap void market purchases</li>
<li>prestige luck bonus from crystallizing</li>
<li>various late-game upgrades (runes, block upgrades, etc.)</li>
</ul>
<hr>
<h2>pity system</h2>
<p>pity is a safety net that prevents absurdly long dry spells on rare drops. it only applies to rarities of roughly <strong>1/100 or rarer</strong> - common rarities don't have pity.</p>
<p><strong>soft pity:</strong> begins at <strong>65% of the maximum threshold</strong>. your odds for that rarity start scaling up smoothly, reaching up to a <strong>10x boost</strong> as you approach the hard pity cap.</p>
<p><strong>hard pity:</strong> if you hit hard pity (roughly 1.5× the statistical expectation without getting a rarity), you are <strong>guaranteed</strong> to roll that rarity on your next eligible roll.</p>
<p>pity resets the moment you obtain the rarity it was tracking.</p>
<hr>
<h2>dry run boost</h2>
<p>if you've been chasing a specific rarity and keep missing it, the game applies an automatic luck boost <em>exclusively</em> for that rarity:</p>
<ul>
<li>kicks in after <strong>5+ failures</strong> on a target rarity</li>
<li>increases by <strong>4% per roll</strong> after the threshold</li>
<li>caps at <strong>55%</strong> (or higher for extremely rare rarities)</li>
<li>resets to 0 the moment you roll the target rarity</li>
</ul>
<blockquote>
<p><strong>example:</strong> you want "paradox" (1/2000) but haven't rolled it in 50 tries.
dry run boost = (50 − 5) × 4% = <strong>1.8× multiplier</strong> just for paradox.</p>
</blockquote>
<hr>
<h2>hot pulse</h2>
<p>hot pulse is a <strong>4-roll bonus window</strong> that activates automatically after you roll a very rare rarity (tier 3 or higher). during this window, all your odds receive a flat <strong>+18% boost</strong> on top of your other multipliers. the bonus expires after 4 rolls.</p>
<hr>
<h2>daily variance</h2>
<p>every day your luck gets a small random offset of <strong>±6%</strong>, calculated from the current utc day. it resets at <strong>midnight utc</strong>. it's a cosmetic quirk - some days are luckier than others, but over time it averages out.</p>
<hr>
<h2>milestone luck (every 100 rolls)</h2>
<p>every <strong>100 rolls</strong>, you receive a <strong>4× luck boost for 1 minute</strong>. a large countdown overlay appears on screen during this window. this is entirely beneficial - nothing to worry about.</p>
<hr>
<h2>anomalies</h2>
<p>anomalies are rare drops earned whenever you roll a rarity rarer than <strong>1/10,000</strong>. each anomaly you consume grants a <strong>permanent +0.5× luck boost</strong> that stacks indefinitely.</p>
<p>you can consume them one at a time or all at once using the buttons in your inventory section. the more anomalies you stack, the more your base luck compounds over time.</p>
<hr>
<h2>roll choice modal</h2>
<p>in certain situations (such as after a mutation), a popup appears giving you three options for what to do with a result:</p>

option | effect
-- | --
keep | adds the rarity to your inventory normally
sell | converts it to points immediately using the standard formula
pass | discards the result entirely - nothing added, no points earned


<hr>
<h2>notification center</h2>
<p>the <strong>bell icon</strong> in the bottom-left corner opens your notification center. it logs everything during your session:</p>
<ul>
<li>anomalies earned</li>
<li>potions activated</li>
<li>gauntlet rewards claimed</li>
<li>items sold</li>
<li>and more</li>
</ul>
<p>unread notifications show a badge on the bell. you can mark individual ones as read, delete them, or clear everything at once. notifications <strong>persist across sessions</strong>.</p>
<hr>
<h2>navigating pages</h2>
<p><strong>desktop:</strong> use the arrow buttons on the left/right screen edges, click the dots at the bottom, or use keyboard shortcuts.</p>
<p><strong>mobile:</strong> swipe left or right anywhere on the screen.</p>
<p>some pages - <strong>mutations</strong>, <strong>starmap</strong>, and <strong>runes</strong> - are hidden until you unlock them by completing the relevant gauntlet tier.</p>
<hr>
<h2>legacy mode</h2>
<p>for players who prefer the old layout, <strong>legacy mode</strong> disables the multi-page swipe system and shows everything stacked vertically on one long page. enable it under settings. in legacy mode, the shop and settings are accessed via floating buttons in the top corners instead of pages.</p></body></html>