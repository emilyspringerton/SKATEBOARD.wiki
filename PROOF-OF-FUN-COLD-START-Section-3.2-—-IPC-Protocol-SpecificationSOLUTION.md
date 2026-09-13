Superseded — September 2026. This architecture was explored and rejected. The token, staking, and bonding layers are not being built. Adding real-money entry to the game economy would have introduced securities, money-transmission, and gambling exposure with no product benefit. The game economy is closed: currency is earned in-game, cannot be purchased, and cannot be cashed out. Retained for provenance.

Welcome to the SKATEBOARD wiki!
<html>
<body>
<!--StartFragment--><p data-start="172" data-end="310">I agree with your instinct:<br data-start="199" data-end="202">
👉 <strong data-start="205" data-end="260">Start with Section 3.2 — IPC Protocol Specification</strong><br data-start="260" data-end="263">
because it answers the killer skeptic question:</p>
<blockquote data-start="312" data-end="365">
<p data-start="314" data-end="365">“What stops a fake client from lying to the miner?”</p>
</blockquote>
<p data-start="367" data-end="394">This is where we formalize:</p>
<ul data-start="395" data-end="502">
<li data-start="395" data-end="415">
<p data-start="397" data-end="415">trust boundaries</p>
</li>
<li data-start="416" data-end="435">
<p data-start="418" data-end="435">message formats</p>
</li>
<li data-start="436" data-end="457">
<p data-start="438" data-end="457">replay protection</p>
</li>
<li data-start="458" data-end="481">
<p data-start="460" data-end="481">entropy attestation</p>
</li>
<li data-start="482" data-end="502">
<p data-start="484" data-end="502">failure handling</p>
</li>
</ul>
<p data-start="504" data-end="588">Below is a <strong data-start="515" data-end="559">graduate-level Yellowpaper section draft</strong> you can drop directly in as:</p>
<hr data-start="590" data-end="593">
<h1 data-start="595" data-end="657">3.2 Inter-Process Communication (IPC) Protocol Specification</h1>
<h2 data-start="659" data-end="680">3.2.1 Design Goals</h2>
<p data-start="682" data-end="829">The IPC protocol connects the <strong data-start="712" data-end="732">Game Client (GC)</strong> and the <strong data-start="741" data-end="761">Node Client (NC)</strong> running on the same host. It must satisfy the following properties:</p>
<ol data-start="831" data-end="1255">
<li data-start="831" data-end="943">
<p data-start="834" data-end="943"><strong data-start="834" data-end="848">Integrity:</strong> The mining node must only accept gameplay signals originating from the authentic game process.</p>
</li>
<li data-start="944" data-end="1011">
<p data-start="947" data-end="1011"><strong data-start="947" data-end="969">Replay Resistance:</strong> Old activity proofs must not be reusable.</p>
</li>
<li data-start="1012" data-end="1097">
<p data-start="1015" data-end="1097"><strong data-start="1015" data-end="1036">Non-Forgeability:</strong> A compromised mining node cannot fabricate gameplay entropy.</p>
</li>
<li data-start="1098" data-end="1179">
<p data-start="1101" data-end="1179"><strong data-start="1101" data-end="1117">Low Latency:</strong> IPC overhead must not degrade real-time gameplay performance.</p>
</li>
<li data-start="1180" data-end="1255">
<p data-start="1183" data-end="1255"><strong data-start="1183" data-end="1203">Crash Isolation:</strong> Failure of either process must not crash the other.</p>
</li>
</ol>
<p data-start="1257" data-end="1383">The IPC channel is considered a <strong data-start="1289" data-end="1317">local untrusted boundary</strong> and must assume the presence of adversarial user-space processes.</p>
<hr data-start="1385" data-end="1388">
<h2 data-start="1390" data-end="1410">3.2.2 Trust Model</h2>
<p data-start="1412" data-end="1436">We define two processes:</p>
<ul data-start="1438" data-end="1688">
<li data-start="1438" data-end="1568">
<p data-start="1440" data-end="1482"><strong data-start="1440" data-end="1461">Game Client (GC):</strong><br data-start="1461" data-end="1464">
Responsible for:</p>
<ul data-start="1485" data-end="1568">
<li data-start="1485" data-end="1496">
<p data-start="1487" data-end="1496">rendering</p>
</li>
<li data-start="1499" data-end="1514">
<p data-start="1501" data-end="1514">input capture</p>
</li>
<li data-start="1517" data-end="1538">
<p data-start="1519" data-end="1538">entropy computation</p>
</li>
<li data-start="1541" data-end="1568">
<p data-start="1543" data-end="1568">gameplay event generation</p>
</li>
</ul>
</li>
<li data-start="1570" data-end="1688">
<p data-start="1572" data-end="1614"><strong data-start="1572" data-end="1593">Node Client (NC):</strong><br data-start="1593" data-end="1596">
Responsible for:</p>
<ul data-start="1617" data-end="1688">
<li data-start="1617" data-end="1637">
<p data-start="1619" data-end="1637">block construction</p>
</li>
<li data-start="1640" data-end="1648">
<p data-start="1642" data-end="1648">mining</p>
</li>
<li data-start="1651" data-end="1663">
<p data-start="1653" data-end="1663">P2P gossip</p>
</li>
<li data-start="1666" data-end="1688">
<p data-start="1668" data-end="1688">consensus validation</p>
</li>
</ul>
</li>
</ul>
<p data-start="1690" data-end="1736">Only the GC is allowed to assert claims about:</p>
<ul data-start="1737" data-end="1788">
<li data-start="1737" data-end="1749">
<p data-start="1739" data-end="1749">frame rate</p>
</li>
<li data-start="1750" data-end="1770">
<p data-start="1752" data-end="1770">user input entropy</p>
</li>
<li data-start="1771" data-end="1788">
<p data-start="1773" data-end="1788">gameplay events</p>
</li>
</ul>
<p data-start="1790" data-end="1866">The NC must verify freshness, consistency, and plausibility of these claims.</p>
<hr data-start="1868" data-end="1871">
<h2 data-start="1873" data-end="1897">3.2.3 Transport Layer</h2>
<p data-start="1899" data-end="1955">The IPC channel uses one of the following OS primitives:</p>
<ul data-start="1957" data-end="2067">
<li data-start="1957" data-end="1991">
<p data-start="1959" data-end="1991">Unix Domain Socket (Linux/macOS)</p>
</li>
<li data-start="1992" data-end="2014">
<p data-start="1994" data-end="2014">Named Pipe (Windows)</p>
</li>
<li data-start="2015" data-end="2067">
<p data-start="2017" data-end="2067">Shared Memory Ring Buffer (optional advanced mode)</p>
</li>
</ul>
<p data-start="2069" data-end="2143">All messages are encoded using a compact binary format (CBOR or Protobuf).</p>
<p data-start="2145" data-end="2200">Each IPC session begins with a cryptographic handshake.</p>
<hr data-start="2202" data-end="2205">
<h2 data-start="2207" data-end="2233">3.2.4 Session Handshake</h2>
<p data-start="2235" data-end="2248">Upon startup:</p>
<p data-start="2250" data-end="2277"><strong data-start="2250" data-end="2277">Step 1: GC → NC (Hello)</strong></p>
<pre class="overflow-visible! px-0!" data-start="2278" data-end="2357"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>HELLO {
  game_pid
  build_hash
  session_nonce (</span><span><span class="hljs-number">256</span></span><span>-</span><span><span class="hljs-type">bit</span></span><span>)
  </span><span><span class="hljs-type">timestamp</span></span><span>
}
</span></span></code></div></div></pre>
<p data-start="2359" data-end="2390"><strong data-start="2359" data-end="2390">Step 2: NC → GC (Challenge)</strong></p>
<pre class="overflow-visible! px-0!" data-start="2391" data-end="2477"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>CHALLENGE {
  </span><span><span class="hljs-type">challenge_nonce</span></span><span>
  </span><span><span class="hljs-variable">required_entropy_window</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> 60</span><span><span class="hljs-type">s</span></span><span>
  </span><span><span class="hljs-variable">min_fps</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-number">24</span></span><span>
}
</span></span></code></div></div></pre>
<p data-start="2479" data-end="2512"><strong data-start="2479" data-end="2512">Step 3: GC → NC (Attestation)</strong></p>
<pre class="overflow-visible! px-0!" data-start="2513" data-end="2598"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">ATTEST</span></span><span> {
  </span><span><span class="hljs-attribute">session_nonce</span></span><span>
  challenge_nonce
  frame_signature
  entropy_seed
}
</span></span></code></div></div></pre>
<p data-start="2600" data-end="2616">The NC verifies:</p>
<ul data-start="2617" data-end="2727">
<li data-start="2617" data-end="2661">
<p data-start="2619" data-end="2661">build_hash matches allowed client versions</p>
</li>
<li data-start="2662" data-end="2696">
<p data-start="2664" data-end="2696">timestamp freshness (&lt; 5s drift)</p>
</li>
<li data-start="2697" data-end="2727">
<p data-start="2699" data-end="2727">nonces match expected values</p>
</li>
</ul>
<p data-start="2729" data-end="2781">If successful, a session key <code data-start="2758" data-end="2769">K_session</code> is derived:</p>
<pre class="overflow-visible! px-0!" data-start="2783" data-end="2838"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">K_session</span></span><span> = H(session_nonce || challenge_nonce)
</span></span></code></div></div></pre>
<p data-start="2840" data-end="2903">All subsequent messages are authenticated with HMAC(K_session).</p>
<hr data-start="2905" data-end="2908">
<h2 data-start="2910" data-end="2945">3.2.5 Activity Heartbeat Message</h2>
<p data-start="2947" data-end="2972">Sent every Δt = 1 second.</p>
<pre class="overflow-visible! px-0!" data-start="2974" data-end="3087"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">HEARTBEAT</span></span><span> {
  </span><span><span class="hljs-attribute">seq_id</span></span><span>
  frame_time_avg
  fps_min
  input_entropy_score
  entropy_hash
  timestamp
  HMAC
}
</span></span></code></div></div></pre>
<p data-start="3089" data-end="3095">Where:</p>
<ul data-start="3097" data-end="3244">
<li data-start="3097" data-end="3159">
<p data-start="3099" data-end="3159"><code data-start="3099" data-end="3159">entropy_hash = H(mouse_deltas || keypresses || timestamps)</code></p>
</li>
<li data-start="3160" data-end="3211">
<p data-start="3162" data-end="3211"><code data-start="3162" data-end="3183">input_entropy_score</code> is computed per Section 6.3</p>
</li>
<li data-start="3212" data-end="3244">
<p data-start="3214" data-end="3244"><code data-start="3214" data-end="3222">seq_id</code> is strictly monotonic</p>
</li>
</ul>
<p data-start="3246" data-end="3263">Validation rules:</p>
<ul data-start="3264" data-end="3363">
<li data-start="3264" data-end="3286">
<p data-start="3266" data-end="3286">seq_id must increase</p>
</li>
<li data-start="3287" data-end="3320">
<p data-start="3289" data-end="3320">timestamp must be within window</p>
</li>
<li data-start="3321" data-end="3335">
<p data-start="3323" data-end="3335">fps_min ≥ 24</p>
</li>
<li data-start="3336" data-end="3363">
<p data-start="3338" data-end="3363">entropy_score ≥ threshold</p>
</li>
</ul>
<p data-start="3365" data-end="3407">Failure → mining intensity forced to zero.</p>
<hr data-start="3409" data-end="3412">
<h2 data-start="3414" data-end="3461">3.2.6 Gameplay Event Message (Proof of Frag)</h2>
<p data-start="3463" data-end="3488">When a kill event occurs:</p>
<pre class="overflow-visible! px-0!" data-start="3490" data-end="3607"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>GAME_EVENT {
  event_type = </span><span><span class="hljs-built_in">KILL</span></span><span>
  match_id
  player_id
  event_nonce
  server_signature
  timestamp
  HMAC
}
</span></span></code></div></div></pre>
<p data-start="3609" data-end="3626">The NC validates:</p>
<ul data-start="3627" data-end="3766">
<li data-start="3627" data-end="3675">
<p data-start="3629" data-end="3675">server_signature using trusted federation keys</p>
</li>
<li data-start="3676" data-end="3700">
<p data-start="3678" data-end="3700">event_nonce uniqueness</p>
</li>
<li data-start="3701" data-end="3722">
<p data-start="3703" data-end="3722">timestamp freshness</p>
</li>
<li data-start="3723" data-end="3766">
<p data-start="3725" data-end="3766">match_id consistency with current session</p>
</li>
</ul>
<p data-start="3768" data-end="3812">Valid events are cached for block inclusion.</p>
<hr data-start="3814" data-end="3817">
<h2 data-start="3819" data-end="3850">3.2.7 Mining Control Message</h2>
<p data-start="3852" data-end="3882">NC → GC (optional UI feedback)</p>
<pre class="overflow-visible! px-0!" data-start="3884" data-end="3973"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">MINING_STATUS</span></span><span> {
  </span><span><span class="hljs-attribute">current_intensity</span></span><span>
  hashrate
  pending_rewards
  block_height
}
</span></span></code></div></div></pre>
<p data-start="3975" data-end="3999">GC displays this in HUD.</p>
<hr data-start="4001" data-end="4004">
<h2 data-start="4006" data-end="4032">3.2.8 Replay Protection</h2>
<p data-start="4034" data-end="4056">Each message includes:</p>
<ul data-start="4057" data-end="4099">
<li data-start="4057" data-end="4067">
<p data-start="4059" data-end="4067"><code data-start="4059" data-end="4067">seq_id</code></p>
</li>
<li data-start="4068" data-end="4081">
<p data-start="4070" data-end="4081"><code data-start="4070" data-end="4081">timestamp</code></p>
</li>
<li data-start="4082" data-end="4099">
<p data-start="4084" data-end="4099"><code data-start="4084" data-end="4099">session_nonce</code></p>
</li>
</ul>
<p data-start="4101" data-end="4138">NC maintains a sliding replay window:</p>
<pre class="overflow-visible! px-0!" data-start="4140" data-end="4252"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-string">if</span></span><span> </span><span><span class="hljs-string">seq_id</span></span><span> </span><span><span class="hljs-string">&lt;=</span></span><span> </span><span><span class="hljs-attr">last_seq_id:</span></span><span> </span><span><span class="hljs-string">reject</span></span><span>
</span><span><span class="hljs-attr">if timestamp older than 5s:</span></span><span> </span><span><span class="hljs-string">reject</span></span><span>
</span><span><span class="hljs-attr">if entropy_hash reused:</span></span><span> </span><span><span class="hljs-string">flag</span></span><span> </span><span><span class="hljs-string">anomaly</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4254" data-end="4268">This prevents:</p>
<ul data-start="4269" data-end="4331">
<li data-start="4269" data-end="4292">
<p data-start="4271" data-end="4292">captured input replay</p>
</li>
<li data-start="4293" data-end="4312">
<p data-start="4295" data-end="4312">message injection</p>
</li>
<li data-start="4313" data-end="4331">
<p data-start="4315" data-end="4331">delayed spoofing</p>
</li>
</ul>
<hr data-start="4333" data-end="4336">
<h2 data-start="4338" data-end="4393">3.2.9 Shared Memory Attestation (Optional Hardening)</h2>
<p data-start="4395" data-end="4459">In hardened mode, GC allocates a read-only shared memory region:</p>
<pre class="overflow-visible! px-0!" data-start="4461" data-end="4559"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">struct</span></span><span> SharedEntropy {
  </span><span><span class="hljs-attribute">float</span></span><span> frame_time;
  </span><span><span class="hljs-attribute">float</span></span><span> entropy_score;
  </span><span><span class="hljs-attribute">uint64</span></span><span> tick_counter;
}
</span></span></code></div></div></pre>
<p data-start="4561" data-end="4594">NC maps this region as read-only.</p>
<p data-start="4596" data-end="4693">GC updates this region each frame.<br data-start="4630" data-end="4633">
NC samples randomly to verify consistency with IPC messages.</p>
<p data-start="4695" data-end="4725">OS memory protection enforces:</p>
<ul data-start="4726" data-end="4758">
<li data-start="4726" data-end="4742">
<p data-start="4728" data-end="4742">GC: write-only</p>
</li>
<li data-start="4743" data-end="4758">
<p data-start="4745" data-end="4758">NC: read-only</p>
</li>
</ul>
<p data-start="4760" data-end="4823">This prevents NC from forging entropy data even if compromised.</p>
<hr data-start="4825" data-end="4828">
<h2 data-start="4830" data-end="4856">3.2.10 Failure Handling</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Condition | Action
-- | --
Missing heartbeat > 3s | Mining paused
Invalid entropy score | Mining paused
Signature failure | Session reset
Repeated anomaly | Client banned
IPC disconnect | Safe shutdown of mining thread

</div></div>
<hr data-start="5805" data-end="5808">
<h2 data-start="5810" data-end="5832">3.2.13 Formal Claim</h2>
<p data-start="5834" data-end="6070"><strong data-start="5834" data-end="5865">Lemma 1 (IPC Authenticity):</strong><br data-start="5865" data-end="5868">
Under the assumption that OS process isolation and cryptographic primitives hold, the Node Client cannot generate valid mining tickets without the Game Client producing real-time entropy and frame data.</p>
<p data-start="6072" data-end="6152"><strong data-start="6072" data-end="6086">Corollary:</strong><br data-start="6086" data-end="6089">
Mining is computationally and behaviorally coupled to gameplay.</p>
<hr data-start="6154" data-end="6157">
<p data-start="6159" data-end="6212">This section alone does three massive things for you:</p>
<p data-start="6214" data-end="6398">✅ Makes PoF enforceable, not philosophical<br data-start="6256" data-end="6259">
✅ Shows you understand adversarial local environments<br data-start="6312" data-end="6315">
✅ Gives implementers an exact spec<br data-start="6349" data-end="6352">
✅ Shuts down the “just fake inputs” argument</p>
<hr data-start="6400" data-end="6403">
<h2 data-start="6405" data-end="6434">Next Best Section to Draft</h2>
<p data-start="6436" data-end="6495">After this, the next most powerful section to formalize is:</p>
<h3 data-start="6497" data-end="6553"><strong data-start="6501" data-end="6553">Section 11.2 Tournament Bond Slashing Conditions</strong></h3>
<p data-start="6555" data-end="6576">Because that answers:</p>
<blockquote data-start="6577" data-end="6660">
<p data-start="6579" data-end="6660">“Who decides cheating?”<br data-start="6602" data-end="6605">
“What triggers slashing?”<br data-start="6632" data-end="6635">
“Can this be abused?”</p>
</blockquote>
<p data-start="6662" data-end="6689">That section should define:</p>
<ul data-start="6690" data-end="6797">
<li data-start="6690" data-end="6721">
<p data-start="6692" data-end="6721">objective slashing predicates</p>
</li>
<li data-start="6722" data-end="6755">
<p data-start="6724" data-end="6755">ZK-proof or replay verification</p>
</li>
<li data-start="6756" data-end="6771">
<p data-start="6758" data-end="6771">appeal window</p>
</li>
<li data-start="6772" data-end="6797">
<p data-start="6774" data-end="6797">bond distribution logic</p>
</li>
</ul>
<p data-start="6799" data-end="6915">If you want, next reply I can draft <strong data-start="6835" data-end="6887">Section 11.2 Tournament Bond Slashing Conditions</strong> in the same level of rigor:</p>
<p data-start="6917" data-end="6934">It would include:</p>
<ul data-start="6935" data-end="7046">
<li data-start="6935" data-end="6950">
<p data-start="6937" data-end="6950">State machine</p>
</li>
<li data-start="6951" data-end="6970">
<p data-start="6953" data-end="6970">Slashing formulas</p>
</li>
<li data-start="6971" data-end="6984">
<p data-start="6973" data-end="6984">Proof types</p>
</li>
<li data-start="6985" data-end="7006">
<p data-start="6987" data-end="7006">On-chain pseudocode</p>
</li>
<li data-start="7007" data-end="7025">
<p data-start="7009" data-end="7025">Abuse resistance</p>
</li>
<li data-start="7026" data-end="7046">
<p data-start="7028" data-end="7046">Incentive analysis</p></li></ul><!--EndFragment-->
</body>
</html>