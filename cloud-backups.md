<html><head></head><body><h1>auth's rng - cloud backups</h1>
<p>cloud backups let you preserve your save data on auth's rng's own server - so you don't lose progress if you clear your browser, switch devices, or something goes wrong.</p>
<hr>
<h2>overview</h2>
<p>cloud backups are <strong>completely opt-in</strong>. nothing is stored remotely until you enable the feature in settings. no account, email, or personal information is ever collected - you're identified only by a randomly generated id stored in your browser.</p>
<hr>
<h2>what data gets backed up</h2>
<p>the following game state keys are included in a cloud backup:</p>
<ul>
<li>inventory (rarities and counts)</li>
<li>total roll count</li>
<li>achievements</li>
<li>anomalies (owned and consumed)</li>
<li>shop points and upgrades</li>
<li>potions (owned and active)</li>
<li>total playtime</li>
<li>daily and weekly claim/streak data</li>
<li>gauntlet data</li>
<li>notifications</li>
<li>and a few other game state keys</li>
</ul>
<p><strong>not included:</strong> personal information, settings/theme data (use settings transfer for that), or anything outside the listed save keys.</p>
<hr>
<h2>your backup key</h2>
<p>your backup key is a <strong>random uuid</strong> stored in your browser's localstorage under the key <code>cloudbackupuid</code>. it is the only thing linking you to your cloud backup data.</p>
<blockquote>
<p>⚠️ <strong>if you clear localstorage without saving this key, you will permanently lose access to your cloud backup.</strong> there is no account recovery.</p>
</blockquote>
<p>you can copy your backup key from the settings page. keep it somewhere safe - a notes app, a text file, anywhere outside the browser.</p>
<hr>
<h2>backup frequency options</h2>

option | description
-- | --
every 30 minutes | most frequent - safest for active sessions
every hour | good balance for most players
every 3 hours | minimal, for low-activity use


<p>backups only occur <strong>when the tab is active</strong>. if you leave the tab idle or your browser sleeps it, no backup is triggered during that time.</p>
<p>you can also press <strong>"backup now"</strong> to force an immediate backup at any time.</p>
<hr>
<h2>restoring a backup</h2>
<p>to restore your save from a cloud backup:</p>
<ol>
<li>make sure your <code>cloudbackupuid</code> key is present in localstorage (i.e. you're on the same browser, or you've re-imported your backup key)</li>
<li>use the <strong>restore/load</strong> option in the cloud backup section of settings</li>
<li>the page will reload with your saved data</li>
</ol>
<p>if you're on a new device or browser, you'll need to manually put your backup key back into localstorage first.</p>
<hr>
<h2>deleting your backup</h2>
<p>there is a <strong>"delete backup"</strong> button in the cloud backup section of settings. this <strong>permanently removes your data from the server</strong>.</p>
<blockquote>
<p>important: <strong>disabling backups does not delete your cloud data.</strong> only the delete button removes it from the server. if you disable and later re-enable, your existing cloud backup is still there.</p>
</blockquote>
<hr>
<h2>privacy</h2>
<ul>
<li>no account or email is required or collected</li>
<li>you are identified solely by the random uuid in your browser</li>
<li>the uuid is generated locally and never tied to any personal information</li>
<li>only the save keys listed above are transmitted - no settings, no browser info, nothing else</li>
</ul>
<hr>
<h2>troubleshooting</h2>
<p><strong>backup not working?</strong></p>
<ul>
<li>make sure the tab is active - backups don't fire when the tab is sleeping or throttled</li>
<li>check that cloud backups are enabled in settings</li>
<li>try "backup now" to force a manual attempt</li>
</ul>
<p><strong>lost my backup key?</strong></p>
<ul>
<li>unfortunately there is no recovery option without the uuid. this is by design - no accounts means no password reset.</li>
<li>going forward, store the key somewhere outside the browser after enabling backups</li>
</ul>
<p><strong>not sure if my backup is current?</strong></p>
<ul>
<li>the settings page shows the timestamp of your last successful backup. check it periodically to confirm backups are running.</li>
</ul></body></html>