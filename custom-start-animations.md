# auth's rng - custom start animations

when you click "custom (javascript)" in the theme editor for start animations, it requires you to use javascript to make your own for full control. however, some users may not be familiar with programming.

<p>the custom start animation system lets you write arbitrary javascript that runs as the game's loading screen. your code runs inside a sandboxed function call and receives everything it needs to build, animate, and dismiss the overlay.</p>
<hr>
<h2>how it works</h2>
<p>when the preset is set to <strong>"custom (javascript)"</strong>, <code>startanim.js</code> calls your code like this:</p>
<pre><code class="language-js">new Function('container', 'bg', 'fg', 'wakeText', 'speedMs', 'dismiss', yourCode)(
  container, bg, fg, wakeText, speedMs, dismissFn
);
</code></pre>
<p>your code runs synchronously at first, then continues asynchronously through <code>requestAnimationFrame</code>, <code>setTimeout</code>, or event listeners. there is no return value, everything happens through side effects on <code>container</code> and calls to <code>dismiss()</code>.</p>
<hr>
<h2>arguments</h2>
<h3><code>container</code> - <code>HTMLDivElement</code></h3>
<p>the fullscreen overlay div. it already exists in the DOM when your code runs, styled as:</p>
<pre><code class="language-css">position: fixed;
inset: 0;
z-index: 999999;
background: &lt;bg&gt;;
display: flex;
justify-content: center;
align-items: center;
overflow: hidden;
opacity: 1;
transition: opacity &lt;speedMs(1200)&gt;ms ease;
</code></pre>
<p><strong>append everything you create to <code>container</code></strong>, not to <code>document.body</code>. when <code>dismiss()</code> is called, it fades <code>container</code> to opacity 0 and then removes it from the DOM.</p>
<p>the <code>.sa-tap</code> element (see below) is already a child of <code>container</code> when your code runs.</p>
<h3><code>bg</code> - <code>string</code></h3>
<p>the background color as a hex string (e.g. <code>"#0e0e0e"</code>). this is already set as <code>container</code>'s background. use it to match colors in canvas fills, gradients, or CSS you inject.</p>
<h3><code>fg</code> - <code>string</code></h3>
<p>the foreground/text color as a hex string (e.g. <code>"#dcdcdc"</code>). use this for text, lines, rings, or anything that should match the theme's text color.</p>
<h3><code>wakeText</code> - <code>string</code></h3>
<p>the "click/tap to wake up..." prompt string configured by the user. it's already set as the text content of the <code>.sa-tap</code> element inside <code>container</code>. you can modify or hide it, but you don't need to create it yourself.</p>
<h3><code>speedMs(normal, fast?, slow?)</code> - <code>function → number</code></h3>
<p>returns a duration in milliseconds adjusted for the user's speed setting.</p>
<pre><code class="language-js">speedMs(600)          // 600ms at normal, 300ms at fast, 1080ms at slow
speedMs(600, 200)     // custom fast value: 200ms at fast
speedMs(600, 200, 900) // fully custom: 200 fast / 600 normal / 900 slow
</code></pre>
<p>if <code>fast</code> or <code>slow</code> are omitted, they default to <code>normal * 0.5</code> and <code>normal * 1.8</code> respectively.</p>
<p><strong>always use <code>speedMs</code> for any duration that should scale with the user's preference.</strong> hardcoded values will feel wrong at fast/slow settings.</p>
<h3><code>dismiss()</code> - <code>function</code></h3>
<p>call this when the animation should end. it:</p>
<ol>
<li>sets <code>container.style.opacity = '0'</code> (the CSS transition handles the fade)</li>
<li>after <code>speedMs(1200)</code> ms, removes <code>container</code> and the <code>#startanim-style</code> element from the DOM</li>
</ol>
<p>once you call <code>dismiss()</code>, the game underneath becomes interactive. do not manipulate <code>container</code> after calling it.</p>
<hr>
<h2>the <code>.sa-tap</code> element</h2>
<p>a <code>div</code> with class <code>sa-tap</code> is pre-created and appended to <code>container</code> before your code runs. it contains <code>wakeText</code> and is styled by the shared stylesheet (see below) to fade in after a delay and pulse indefinitely.</p>
<pre><code class="language-js">const tap = container.querySelector('.sa-tap');

tap.style.display = 'none';      // hide it entirely
tap.textContent = 'ready.';      // change the text
tap.style.opacity = '0.8';       // override opacity manually
</code></pre>
<p>the default CSS animates it to <code>opacity: 0.6</code> after <code>speedMs(800)</code> ms and then pulses it. if you want it to appear only after your animation reaches a certain point, hide it with <code>display:none</code> at the start and reveal it later:</p>
<pre><code class="language-js">const tap = container.querySelector('.sa-tap');
tap.style.display = 'none';

// later, once your animation is "done":
tap.style.display = '';
tap.style.opacity = '0';
tap.style.transition = `opacity ${speedMs(600)}ms ease`;
requestAnimationFrame(() =&gt; { tap.style.opacity = '0.6'; });
</code></pre>
<hr>
<h2>the shared stylesheet - <code>#startanim-style</code></h2>
<p>a <code>&lt;style id="startanim-style"&gt;</code> element is injected into <code>&lt;head&gt;</code> by <code>buildContainer</code>. it contains the base CSS for <code>.sa-container</code> and <code>.sa-tap</code>, including pre-defined keyframes:</p>
<pre><code class="language-css">@keyframes sa-fadein {
  from { opacity: 0; transform: translateY(10px); }
  to   { opacity: 0.6; transform: translateY(0); }
}
@keyframes sa-pulse {
  0%, 100% { opacity: 0.6; }
  50%       { opacity: 0.25; }
}
</code></pre>
<p>you can append more CSS to it:</p>
<pre><code class="language-js">const sheet = document.getElementById('startanim-style');
sheet.textContent += `
  @keyframes my-spin {
    from { transform: rotate(0deg); }
    to   { transform: rotate(360deg); }
  }
  .my-thing {
    animation: my-spin ${speedMs(1200)}ms linear infinite;
  }
`;
</code></pre>
<p>do not replace <code>sheet.textContent</code> entirely! only append to it.</p>
<hr>
<h2>structure of a minimal animation</h2>
<p>every custom animation follows this pattern:</p>
<pre><code class="language-js">// 1. build your visuals and append to container
const el = document.createElement('div');
/* style el */
container.appendChild(el);

// 2. optionally hide/customise the tap prompt
const tap = container.querySelector('.sa-tap');
tap.style.display = 'none';

// 3. define what happens when the user interacts
function startDismiss() {
  tap.style.display = 'none';
  // run your exit animation
  // then call dismiss() when it's done
  setTimeout(dismiss, speedMs(600));
}

// 4. wire up the interaction
container.addEventListener('click', startDismiss, { once: true });
container.addEventListener('touchstart', startDismiss, { once: true, passive: true });
</code></pre>
<p>always bind both <code>click</code> and <code>touchstart</code> so it works on mobile. use <code>{ once: true }</code> to prevent double-firing.</p>
<hr>
<h2>using canvas</h2>
<p>canvas is the most powerful option for complex animations:</p>
<pre><code class="language-js">const canvas = document.createElement('canvas');
Object.assign(canvas.style, {
  position: 'absolute',
  inset: '0',
  width: '100%',
  height: '100%',
});
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;
container.appendChild(canvas);

const ctx = canvas.getContext('2d');
const W = canvas.width, H = canvas.height;
const cx = W / 2, cy = H / 2;
</code></pre>
<p>for the animation loop, use <code>requestAnimationFrame</code> and store the id so you can cancel it when dismissing:</p>
<pre><code class="language-js">let rafId;

function tick() {
  ctx.clearRect(0, 0, W, H);
  // draw stuff
  rafId = requestAnimationFrame(tick);
}
tick();

function startDismiss() {
  cancelAnimationFrame(rafId);
  // exit animation, then:
  dismiss();
}
</code></pre>
<p>if you use a semi-transparent fill instead of <code>clearRect</code>, you get a motion blur / trail effect:</p>
<pre><code class="language-js">ctx.fillStyle = bg + 'aa'; // bg hex + alpha (aa = ~67% opaque)
ctx.fillRect(0, 0, W, H);
</code></pre>
<hr>
<h2>injecting CSS animations</h2>
<p>for CSS-driven animations, inject keyframes into the shared stylesheet and assign classes or inline animation strings to your elements:</p>
<pre><code class="language-js">const sheet = document.getElementById('startanim-style');
sheet.textContent += `
  @keyframes sa-myslide {
    from { transform: translateX(-100vw); opacity: 0; }
    to   { transform: translateX(0);     opacity: 1; }
  }
`;

const box = document.createElement('div');
box.style.animation = `sa-myslide ${speedMs(800)}ms cubic-bezier(0.4, 0, 0.2, 1) forwards`;
container.appendChild(box);
</code></pre>
<p>prefix your keyframe names with <code>sa-</code> to avoid colliding with the game's own CSS.</p>
<hr>
<h2>timing patterns</h2>
<h3>wait for a css animation to finish</h3>
<pre><code class="language-js">el.addEventListener('animationend', () =&gt; {
  // safe to reveal tap prompt or run next step
}, { once: true });
</code></pre>
<h3>sequential steps with setTimeout</h3>
<pre><code class="language-js">function startDismiss() {
  // step 1: collapse
  el.style.transform = 'scale(0)';
  el.style.transition = `transform ${speedMs(400)}ms ease`;

  setTimeout(() =&gt; {
    // step 2: fade
    dismiss();
  }, speedMs(400));
}
</code></pre>
<h3>detect when all particles/steps are done inside a raf loop</h3>
<pre><code class="language-js">let done = false;

function tick() {
  // update things...
  const allFinished = particles.every(p =&gt; p.progress &gt;= 1);
  if (allFinished &amp;&amp; !done) {
    done = true;
    // reveal tap prompt
    const tap = container.querySelector('.sa-tap');
    tap.style.display = '';
  }
  rafId = requestAnimationFrame(tick);
}
</code></pre>
<hr>
<h2>colors and theming</h2>
<p><code>bg</code> and <code>fg</code> are plain hex strings. to use them at partial opacity in canvas:</p>
<pre><code class="language-js">ctx.fillStyle = fg + '33'; // hex alpha: 33 = ~20%
ctx.strokeStyle = fg + 'aa'; // aa = ~67%
</code></pre>
<p>for CSS rgba, you need to convert manually or use a helper:</p>
<pre><code class="language-js">function hexAlpha(hex, a) {
  const r = parseInt(hex.slice(1,3),16);
  const g = parseInt(hex.slice(3,5),16);
  const b = parseInt(hex.slice(5,7),16);
  return `rgba(${r},${g},${b},${a})`;
}

ctx.fillStyle = hexAlpha(bg, 0.85);
el.style.background = hexAlpha(fg, 0.1);
</code></pre>
<p>for hue-shifted accent colors that still feel on-theme, use <code>hsl</code> with a fixed saturation/lightness and vary the hue:</p>
<pre><code class="language-js">ctx.fillStyle = `hsla(220, 85%, 70%, 0.8)`; // always blue-ish
</code></pre>
<hr>
<h2>gotchas</h2>
<p><strong>do not use <code>document.body.appendChild</code></strong> for your animation elements. use <code>container.appendChild</code>. elements outside <code>container</code> won't be cleaned up by <code>dismiss()</code>.</p>
<p><strong>do not replace <code>container</code> itself.</strong> only modify its children and style.</p>
<p><strong>cancel your <code>requestAnimationFrame</code> loop before calling <code>dismiss()</code></strong>, otherwise the loop continues running on a removed element.</p>
<p><strong><code>speedMs</code> calls inside async callbacks</strong> (setTimeout, event handlers, rAF) use <code>config.speed</code> at call-time, which is correct, the speed setting is live for the duration of the preview.</p>
<p><strong>the <code>.sa-tap</code> prompt is already appended</strong> when your code runs. you don't need to create it. if you recreate it yourself you'll end up with two.</p>
<p><strong><code>dismiss()</code> is the raw internal function</strong>. it already handles the fade transition set on <code>.sa-container</code>. don't manually set <code>container.style.opacity</code> before calling <code>dismiss()</code> unless you want to control the transition yourself (e.g. for a flash effect before the normal fade).</p>
<hr>
<h2>examples</h2>
<p>these examples are here for you if you don't really want to program things youself. however: these examples already exist as presets, just more simpler versions instead.</p>
<h3>minimal - instant fade on click</h3>
<pre><code class="language-js">const tap = container.querySelector('.sa-tap');

container.addEventListener('click', () =&gt; {
  tap.style.display = 'none';
  container.style.transition = `opacity ${speedMs(400)}ms ease`;
  container.style.opacity = '0';
  setTimeout(dismiss, speedMs(400));
}, { once: true });
</code></pre>
<h3>text reveal with typewriter</h3>
<pre><code class="language-js">const sheet = document.getElementById('startanim-style');
sheet.textContent += `
  @keyframes sa-cursor { 0%,100%{opacity:1} 50%{opacity:0} }
  .sa-custom-tw {
    font-family: monospace;
    font-size: 1.2em;
    color: ${fg};
    letter-spacing: 0.1em;
    overflow: hidden;
    white-space: nowrap;
    width: 0;
    border-right: 2px solid ${fg};
    animation:
      sa-tw-out ${speedMs(1600)}ms steps(20) forwards ${speedMs(300)}ms,
      sa-cursor 0.7s step-end infinite;
  }
  @keyframes sa-tw-out {
    from { width: 0; }
    to   { width: 20ch; border-right-color: transparent; }
  }
`;

const tw = document.createElement('div');
tw.className = 'sa-custom-tw';
tw.textContent = 'your text here   ';
container.appendChild(tw);

const tap = container.querySelector('.sa-tap');
tap.style.display = 'none';

setTimeout(() =&gt; {
  tap.style.display = '';
}, speedMs(2200));

function startDismiss() {
  tap.style.display = 'none';
  tw.style.transition = `opacity ${speedMs(300)}ms`;
  tw.style.opacity = '0';
  setTimeout(dismiss, speedMs(300));
}

container.addEventListener('click', startDismiss, { once: true });
container.addEventListener('touchstart', startDismiss, { once: true, passive: true });
</code></pre>
<h3>canvas - expanding rings</h3>
<pre><code class="language-js">const canvas = document.createElement('canvas');
Object.assign(canvas.style, { position:'absolute', inset:'0', width:'100%', height:'100%' });
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;
container.appendChild(canvas);

const ctx = canvas.getContext('2d');
const W = canvas.width, H = canvas.height, cx = W/2, cy = H/2;
const tap = container.querySelector('.sa-tap');
tap.style.display = 'none';

const rings = [];
let frame = 0, rafId, dismissing = false;

function addRing() {
  rings.push({ r: 0, maxR: Math.max(W, H), alpha: 0.8 });
}

addRing();
const interval = setInterval(addRing, speedMs(600));

setTimeout(() =&gt; {
  clearInterval(interval);
  tap.style.display = '';
}, speedMs(1800));

function tick() {
  ctx.fillStyle = bg;
  ctx.fillRect(0, 0, W, H);
  frame++;

  for (let i = rings.length - 1; i &gt;= 0; i--) {
    const ring = rings[i];
    ring.r += speedMs(4, 8, 2);
    ring.alpha = Math.max(0, 1 - ring.r / ring.maxR);

    ctx.beginPath();
    ctx.arc(cx, cy, ring.r, 0, Math.PI * 2);
    ctx.strokeStyle = fg;
    ctx.lineWidth = 1.5;
    ctx.globalAlpha = ring.alpha * 0.7;
    ctx.stroke();
    ctx.globalAlpha = 1;

    if (ring.r &gt;= ring.maxR) rings.splice(i, 1);
  }

  rafId = requestAnimationFrame(tick);
}
tick();

function startDismiss() {
  if (dismissing) return;
  dismissing = true;
  clearInterval(interval);
  cancelAnimationFrame(rafId);
  tap.style.display = 'none';

  let alpha = 1;
  function flash() {
    alpha -= 0.06;
    ctx.fillStyle = `rgba(255,255,255,${Math.max(0, alpha * 0.7)})`;
    ctx.fillRect(0, 0, W, H);
    if (alpha &gt; 0) requestAnimationFrame(flash);
    else dismiss();
  }
  ctx.fillStyle = 'rgba(255,255,255,0.9)';
  ctx.fillRect(0, 0, W, H);
  setTimeout(() =&gt; requestAnimationFrame(flash), 40);
}

container.addEventListener('click', startDismiss, { once: true });
container.addEventListener('touchstart', startDismiss, { once: true, passive: true });
</code></pre>
<hr>
<h2>quick reference</h2>

thing | how
-- | --
add an element | container.appendChild(el)
get the tap prompt | container.querySelector('.sa-tap')
hide the tap prompt | tap.style.display = 'none'
add css/keyframes | document.getElementById('startanim-style').textContent += '...'
speed-aware duration | speedMs(normalMs, fastMs?, slowMs?)
end the animation | dismiss()
cancel a raf loop | cancelAnimationFrame(rafId) before calling dismiss()
semi-transparent bg | bg + 'aa' (hex alpha suffix)
theme-aware color | use fg for lines/text, bg for backgrounds

</body></html>