<html><head></head><body><h1>auth's rng - leaderboard</h1>
<p>the leaderboard is an opt-in global ranking system where players compete by stats like total rolls, playtime, points, and rarest rarity collected.</p>
<hr>
<h2>overview</h2>
<p>participation is entirely <strong>opt-in</strong> - you have to actively join. once joined, your stats are submitted automatically in the background while you play.</p>
<hr>
<h2>requirements to join</h2>
<ul>
<li>at least <strong>1,100 total rolls</strong></li>
<li>choose a <strong>permanent username</strong> (cannot be changed after joining)</li>
</ul>
<hr>
<h2>username</h2>
<p>your username is chosen when you first join the leaderboard and <strong>cannot be changed</strong> afterward. choose carefully - it will permanently represent you in the rankings.</p>
<hr>
<h2>what stats are tracked</h2>

stat | description
-- | --
total rolls | lifetime roll count
total rarities collected | number of unique rarities in your index
rarest rarity | name and denominator of your single rarest find
total playtime | in-game time in seconds
current points | your point total at time of last submission


<p>no personal information, settings data, or anything beyond these five stats is ever sent.</p>
<hr>
<h2>how stats are submitted</h2>
<p>your stats are read from localstorage and sent to the leaderboard server <strong>automatically every 15 minutes</strong> while you're actively playing. you can also press <strong>"update now"</strong> in settings to force an immediate submission.</p>
<p>the leaderboard uses the <strong>same random uuid</strong> as cloud backups - so you have one identity across both systems. there's no separate account or login.</p>
<hr>
<h2>opting out</h2>
<p>there is an <strong>"opt out"</strong> button in settings that permanently deletes your leaderboard entry.</p>
<blockquote>
<p><strong>note:</strong> after opting out, you <strong>cannot re-join with the same username</strong>. if you want to re-join, you'd need a new username.</p>
</blockquote>
<hr>
<h2>privacy</h2>
<ul>
<li>no personal information is ever collected or submitted</li>
<li>you're identified by the same randomly generated uuid used for cloud backups</li>
<li>only the five stats listed above are transmitted</li>
<li>opting out permanently removes your entry from the server</li>
</ul>
<hr>
<h2>tips</h2>
<ul>
<li><strong>total rolls</strong> is the most straightforward ranking - auto-roll with dopamine attack (runes upgrade) if you want to climb it.</li>
<li><strong>rarest rarity</strong> is the prestige stat - it shows the single most impressive drop you've ever landed.</li>
<li>submit an <strong>"update now"</strong> after a particularly good session to make sure your rarest rarity and points are current.</li>
<li>your leaderboard rank updates as other players submit too, so rankings shift over time even without you playing.</li>
</ul></body></html>