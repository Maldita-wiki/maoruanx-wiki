---
sidebar_position: 1
title: éè¦å¯ç¨ JavaScript
slug: /game/robrun/ls/use
---

<article><div class="theme-doc-markdown markdown"><header><h1>LS ä½¿ç¨æç¨</h1></header>
<p><strong><span class="text-grey">LS èåæ³¨åãä¸è½½åä½¿ç¨è¯¦ç»æç¨</span></strong></p>
<!-- -->
<h2 class="anchor anchorTargetStickyNavbar_tleR" id="preface"><strong>åè¨</strong><a aria-label="prefaceçç´æ¥é¾æ¥" class="hash-link" href="#preface" title="prefaceçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="theme-admonition theme-admonition-tip admonition_WCGJ alert alert--success"><div class="admonitionHeading_GCBg"><span class="admonitionIcon_L39b"><svg viewbox="0 0 12 16"><path d="M6.5 0C3.48 0 1 2.19 1 5c0 .92.55 2.25 1 3 1.34 2.25 1.78 2.78 2 4v1h5v-1c.22-1.22.66-1.75 2-4 .45-.75 1-2.08 1-3 0-2.81-2.48-5-5.5-5zm3.64 7.48c-.25.44-.47.8-.67 1.11-.86 1.41-1.25 2.06-1.45 3.23-.02.05-.02.11-.02.17H5c0-.06 0-.13-.02-.17-.2-1.17-.59-1.83-1.45-3.23-.2-.31-.42-.67-.67-1.11C2.44 6.78 2 5.65 2 5c0-2.2 2.02-4 4.5-4 1.22 0 2.36.42 3.22 1.19C10.55 2.94 11 3.94 11 5c0 .66-.44 1.78-.86 2.48zM4 14h5c-.23 1.14-1.3 2-2.5 2s-2.27-.86-2.5-2z" fill-rule="evenodd"></path></svg></span>æ¸©é¦¨æç¤º</div><div class="admonitionContent_pbrs"><ul>
<li class=""><strong>ä¿å­å¥½èªå·±çæ¿æ´»ç è·æ³¨åçè´¦å·å¯ç , è¥ä¸¢å¤±æ æ³æ¾ååæèªè´</strong></li>
<li class=""><strong>æ¬æç¨ä»åæ­£å¸¸æ­¥éª¤æ¼ç¤º, æ ¹æ®æç¨æä½åºç°é®é¢ä¼åèç³»ä½ çåå®¶è§£å³</strong></li>
<li class=""><strong>è¯·ä»ç»éè¯»ææåå®¹ä¸æç¤º,éå°é®é¢å°è¯åèªå·±è§£å³ (å¦åå© AI å·¥å·)</strong></li>
<li class=""><strong>æç¨å¯è½å·ææ¶ææ§,è¥ä¸éç¨è¯·åæ¶èç³»æ</strong></li>
</ul></div></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_tleR" id="status"><strong>èåç¶æ</strong><a aria-label="statusçç´æ¥é¾æ¥" class="hash-link" href="#status" title="statusçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="custom-link-card-container"><ul>
<li class=""><a class="" href="https://guide.maoruanx.com/home/state/#robrun" rel="noopener noreferrer" target="_blank">ðèåç¶æ</a></li>
</ul></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_tleR" id="condition"><strong>å¿å¤ç¯å¢</strong><a aria-label="conditionçç´æ¥é¾æ¥" class="hash-link" href="#condition" title="conditionçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="environment-unified"><div class="environment-unified__heading">ä½¿ç¨åæ£æ¥</div><ol>
<li class=""><a class="" href="https://guide.maoruanx.com/misc/win/systemprotection" rel="noopener noreferrer" target="_blank"><strong>å³é­ææææ¯è½¯ä»¶</strong></a> <strong>(å¦ç¡®è®¤å·²å³å¹²åè¯·æ è§) /</strong> <strong><span class="text-blue"><code>å³é­CE ç­è°è¯è½¯ä»¶</code></span></strong></li>
<li class=""><a class="" href="https://guide.maoruanx.com/misc/win/kernel" rel="noopener noreferrer" target="_blank"><strong>å³é­Windowsåæ ¸éç¦»</strong></a></li>
</ol><div class="environment-unified__foot">è¯·ä»¥æ¬é¡µè¦æ±ä¸ºåï¼ä¸åèåçå¿å¤ç¯å¢å¯è½ä¸åã</div></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_tleR" id="download"><strong>ä¸è½½</strong><a aria-label="downloadçç´æ¥é¾æ¥" class="hash-link" href="#download" title="downloadçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="theme-admonition theme-admonition-info admonition_WCGJ alert alert--info"><div class="admonitionHeading_GCBg"><span class="admonitionIcon_L39b"><svg viewbox="0 0 14 16"><path d="M7 2.3c3.14 0 5.7 2.56 5.7 5.7s-2.56 5.7-5.7 5.7A5.71 5.71 0 0 1 1.3 8c0-3.14 2.56-5.7 5.7-5.7zM7 1C3.14 1 0 4.14 0 8s3.14 7 7 7 7-3.14 7-7-3.14-7-7-7zm1 3H6v5h2V4zm0 6H6v2h2v-2z" fill-rule="evenodd"></path></svg></span>å°è´´å£«</div><div class="admonitionContent_pbrs"><p><strong>æ°¸è¿å»æä¸ä¸ªå¥½ä¹ æ¯:ä¸è½½ä»»ä½ç¨åºä¸è¦ä¸å°å« ä¸­æ/ä¸­æç¬¦å·/å¥æªå­ç¬¦ çæä»¶å¤¹ä¸­,è¿å¯è½å¯¼è´é¨åç¨åºè¿è¡ä¸äº;å¹¶å»ºè®®å°åä¸ªç¨åº/åç¼©åæ¾å¥åç¬çæä»¶å¤¹ä¸­,é²æ­¢é¨åç¨åºéæ¾åºå¾å¤é²ææä»¶æè§£ååºå¤ªå¤æä»¶å½±åæ´æ´åº¦</strong></p></div></div>
<div class="custom-link-card-container"><p><a class="" href="https://shark.lanzn.com/s/robls" rel="noopener noreferrer" target="_blank">LSå®æ¹å¯å¨å¨ä¸è½½</a></p></div>
<div style="text-align:center"><p><img alt="" class="img_SS3x" decoding="async" loading="lazy" src="/media-original/035LMUtOaWXgSreidYsZCQ.png"/></p></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_tleR" id="injection"><strong>å è½½</strong><a aria-label="injectionçç´æ¥é¾æ¥" class="hash-link" href="#injection" title="injectionçç´æ¥é¾æ¥" translate="no">â</a></h2>
<p><strong>åå¯¹çæä¸è½½çLS<span class="text-blue"><code>å¯å¨å¨</code></span></strong> <strong><span class="text-blue"><code>å³é®</code></span></strong> <strong>-</strong> <strong><span class="text-blue"><code>ä»¥ç®¡çåèº«ä»½è¿è¡</code></span></strong></p>
<div style="text-align:center"><p><img alt="" class="img_SS3x" decoding="async" loading="lazy" src="/media-original/035LMWmyXOFxM83RsmSKiK.png"/></p></div>
<p><strong>å¨æå¼çLSå¯å¨å¨æ¡å<span class="text-blue"><code>ç²è´´è´­ä¹°æå¾çæ¿æ´»ç </code></span></strong> <strong>ç¹å»</strong> <strong><span class="text-blue"><code>AUTHENTICATE ç»å½</code></span></strong></p>
<div style="text-align:center"><p><img alt=" " class="img_SS3x" decoding="async" loading="lazy" src="/media-original/035LMsArbyJrSQN10mHPgK.png"/></p></div>
<p><strong>ç»å½åæå¼Steam,ç¡®ä¿Steamå·²ç»å½å¹¶å¨åå°å¤äºè¿è¡ç¶æ,ç¶åæ ¹æ®ä¸å¾ç»§ç»­æä½</strong></p>
<div style="text-align:center"><p><img alt=" " class="img_SS3x" decoding="async" loading="lazy" src="/media-original/035LMsCJyh2Vll4vUt6E6R.png"/></p></div>
<p><strong>éè¿LSæ¨¡æå¨æåå¯å¨æ¸¸æ,å³ä»£è¡¨ä¼ªè£å®æ</strong></p>
<div style="text-align:center"><p><img alt=" " class="img_SS3x" decoding="async" loading="lazy" src="/media-original/035LMsCbcOxXRtGCFj1HBx.png"/></p></div>
<div class="ls26-support"><div class="ls26-support__head"><span>LS EAC æ¨¡æå¨</span> <span>ç®åå·²æ¯æï¼</span></div><div class="ls26-support__grid" role="list"><div class="ls26-support__card" role="listitem"><svg aria-hidden="true" focusable="false" height="22" viewbox="0 0 24 24" width="22"><rect height="13.5" rx="2.8" width="13.5" x="7.5" y="3"></rect><path d="M16.5 19v.2a1.8 1.8 0 0 1-1.8 1.8H5.8A2.8 2.8 0 0 1 3 18.2V9.3a1.8 1.8 0 0 1 1.8-1.8H5 M7.5 7.1H21"></path></svg><span class="ls26-support__name">åå¤§èåçåå¼å¤å¼å¼å®¹æ§æ¯æ</span></div><div class="ls26-support__card" role="listitem"><svg aria-hidden="true" focusable="false" height="22" viewbox="0 0 24 24" width="22"><path d="M3 8V6a3 3 0 0 1 3-3h2m8 0h2a3 3 0 0 1 3 3v2m0 8v2a3 3 0 0 1-3 3h-2m-8 0H6a3 3 0 0 1-3-3v-2M6.8 14.1V12a5.2 5.2 0 1 1 10.4 0v1.7M9.5 16a12 12 0 0 0 .55-4 1.95 1.95 0 0 1 3.9 0c0 1.7-.15 3.6-.75 5.2"></path></svg><span class="ls26-support__name">ç»è¿ä¼ªè£è¢«å°ç¦çHWID</span></div><div class="ls26-support__card" role="listitem"><svg aria-hidden="true" focusable="false" height="22" viewbox="0 0 24 24" width="22"><rect height="14" rx="3" width="14" x="5" y="5"></rect><rect height="6" rx="1" width="6" x="9" y="9"></rect><path d="M9 2v3m6-3v3M9 19v3m6-3v3M2 9h3m-3 6h3M19 9h3m-3 6h3"></path></svg><span class="ls26-support__badge">èåµæä¸äº«</span> <span class="ls26-support__name">ç»è¿ä¼ªè£TPM</span> <span class="ls26-support__note">(ä¹å°±æ¯ä½ å¯ä»¥ç¦ç¨TPM,ä½æ¯LSå¯å¨æ¸¸æå,ä¼å¸®ä½ ä¼ªè£æå¼å¯ç¶æ)</span></div><div class="ls26-support__card" role="listitem"><svg aria-hidden="true" focusable="false" height="22" viewbox="0 0 24 24" width="22"><path d="M12 2.5c2.8 1.85 5.4 2.85 8 3.5v5.15c0 5.35-3.55 8.55-8 10.35-4.45-1.8-8-5-8-10.35V6c2.6-.65 5.2-1.65 8-3.5Z M8.5 11.85l2.35 2.35 4.65-4.65"></path></svg><span class="ls26-support__badge">èåµæä¸äº«</span> <span class="ls26-support__name">ç»è¿ä¼ªè£SB/å®å¨å¯å¨</span> <span class="ls26-support__note">(ä¹å°±æ¯ä½ å¯ä»¥ç¦ç¨å®å¨å¯å¨,ä½æ¯LSå¯å¨æ¸¸æå,ä¼å¸®ä½ ä¼ªè£æå¼å¯ç¶æ)</span></div></div></div>
<h2 class="anchor anchorTargetStickyNavbar_tleR" id="fqa"><strong>å¦è¥å¯å¨å¤±è´¥</strong><a aria-label="fqaçç´æ¥é¾æ¥" class="hash-link" href="#fqa" title="fqaçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div style="text-align:center"><p><img alt=" " class="img_SS3x" decoding="async" loading="lazy" src="/media-original/035LMsCSwOr807h715NKlN.png"/></p></div></div></article>