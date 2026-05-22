<html><head></head><body><h1>auth's rng - shop system</h1>
<p>a full breakdown of points, selling, shop upgrades, and potions.</p>
<hr>
<h2>earning points</h2>
<p><strong>double-click</strong> any rarity in your inventory to "sell it out" for points. you keep the rarity in your inventory, but it gets marked as <strong>sold</strong>. the rarer the rarity, the more points you receive.</p>
<h3>points formula</h3>
<pre><code>points = rarity denominator ÷ point divisor (rounded up)
</code></pre>
<p>the default point divisor is <strong>3</strong>.</p>
<blockquote>
<p><strong>example:</strong> a 1/90 rarity = 90 ÷ 3 = <strong>30 points</strong></p>
</blockquote>
<p>if you have multiple unsold copies of a rarity, all of them are sold at once for a larger combined payout.</p>
<hr>
<h2>the "sold" marker</h2>
<p>after selling out a rarity:</p>
<ul>
<li>it receives a <strong>"sold" marker</strong> and cannot be sold again immediately.</li>
<li>once you roll another copy of that rarity, the sold marker <strong>clears automatically</strong>.</li>
<li>you can then sell the new copy (or copies) again.</li>
</ul>
<hr>
<h2>auto-sell threshold</h2>
<p>in <strong>settings</strong>, you can configure an auto-sell threshold. any rarity with a denominator <em>below</em> your set value is automatically sold for points the moment you roll it - no clicking required.</p>
<ul>
<li>set it to <strong>0</strong> to disable auto-sell entirely.</li>
<li>ideal for <strong>passive point farming</strong> during auto-roll sessions.</li>
</ul>
<blockquote>
<p><strong>example:</strong> setting the threshold to 50 means anything with a denominator under 50 (i.e. more common than 1/50) sells instantly.</p>
</blockquote>
<hr>
<h2>shop upgrades</h2>
<p>spend your points in the shop to permanently improve your run.</p>
<h3>luck boost</h3>
<ul>
<li><strong>effect:</strong> +1.1× multiplicative luck per level</li>
<li><strong>max level:</strong> 100</li>
<li><strong>notes:</strong> cost scales with each level. this is one of your primary luck sources early on.</li>
</ul>
<h3>roll speed</h3>
<ul>
<li><strong>effect:</strong> decreases roll animation time by 0.2 seconds per level</li>
<li><strong>max level:</strong> 3</li>
<li><strong>notes:</strong> minimum roll time is 0.25 seconds. useful for faster manual rolling and more rolls per minute.</li>
</ul>
<h3>point multiplier</h3>
<ul>
<li><strong>effect:</strong> reduces the point divisor by 0.2 per level</li>
<li><strong>max level:</strong> 10 (divisor reaches 1.0, meaning full rarity value in points)</li>
<li><strong>default divisor:</strong> 3.0</li>
</ul>

level | divisor | 1/90 rarity worth
-- | -- | --
0 | 3.0 | 30 pts
5 | 2.0 | 45 pts
10 | 1.0 | 90 pts


<h3>rarity magnet</h3>
<ul>
<li><strong>effect:</strong> +1.1× luck toward rarities you haven't collected yet, per level</li>
<li><strong>max level:</strong> 5</li>
<li><strong>notes:</strong> great for filling out your rarity index.</li>
</ul>
<h3>point printer</h3>
<ul>
<li><strong>effect:</strong> passively generates +1 point per second per level</li>
<li><strong>max level:</strong> none - scales indefinitely</li>
<li><strong>notes:</strong> at level 100 = 100 pts/sec. at level 300 = 300 pts/sec. this becomes a dominant income source at high levels.</li>
</ul>
<h3>duplicate chance</h3>
<ul>
<li><strong>effect:</strong> each level adds a 1% chance that any roll produces an extra copy of the result</li>
<li><strong>max level:</strong> 10 (10% chance)</li>
<li><strong>notes:</strong> stacks on top of the duplicate potion. useful for building up copies for repeated selling.</li>
</ul>
<hr>
<h2>potions</h2>
<p>potions are temporary boosts you can buy with points and activate whenever you choose. they run down in <strong>real time</strong>, so use them wisely - especially before a milestone luck window or gauntlet push.</p>
<h3>luck potions</h3>
<p>available in multiple tiers, ranging from <strong>2× to 1500× luck</strong>, lasting <strong>20–30 seconds</strong> each. active potions <strong>stack multiplicatively</strong> with each other and with your base luck multiplier for potentially enormous combined odds.</p>
<h3>duplicate potion</h3>
<p>gives you <strong>double results</strong> on your next 10 rolls - each roll produces two rarities instead of one.</p>
<h3>stacking potions</h3>
<p>you can have multiple potions active simultaneously. activating a 100× luck potion while another is running stacks the multipliers together. plan your potion use around milestone luck windows (every 100 rolls) and hot pulse for maximum efficiency.</p>
<hr>
<h2>wishing well</h2>
<p>the wishing well (found on its own page) lets you gamble your points:</p>
<ul>
<li>throw in any amount of points</li>
<li><strong>40% chance</strong> to get back <strong>double</strong> what you threw in</li>
<li><strong>60% chance</strong> to lose it all</li>
<li>has a cooldown between uses</li>
</ul>
<p>your well stats are tracked: total thrown, total received, times thrown, and success rate. quick-bet buttons (10, 50, 100, 500 points) are available for small tosses. the house wins on average - treat it as a fun way to gamble excess points, not a reliable income strategy.</p></body></html>