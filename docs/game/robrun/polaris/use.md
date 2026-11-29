---
sidebar_position: 1
title: éè¦å¯ç¨ JavaScript
slug: /game/robrun/polaris/use
---

<article><div class="theme-doc-markdown markdown"><header><h1>Polaris ä½¿ç¨æç¨</h1></header>
<p><strong><span class="text-grey">Polaris èåæ³¨åãä¸è½½åä½¿ç¨è¯¦ç»æç¨</span></strong></p>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="preface"><strong>åè¨</strong><a aria-label="prefaceçç´æ¥é¾æ¥" class="hash-link" href="#preface" title="prefaceçç´æ¥é¾æ¥" translate="no">â</a></h2>
<!-- -->
<div class="theme-admonition theme-admonition-tip admonition_xJq3 alert alert--success"><div class="admonitionHeading_Gvgb"><span class="admonitionIcon_Rf37"><svg viewbox="0 0 12 16"><path d="M6.5 0C3.48 0 1 2.19 1 5c0 .92.55 2.25 1 3 1.34 2.25 1.78 2.78 2 4v1h5v-1c.22-1.22.66-1.75 2-4 .45-.75 1-2.08 1-3 0-2.81-2.48-5-5.5-5zm3.64 7.48c-.25.44-.47.8-.67 1.11-.86 1.41-1.25 2.06-1.45 3.23-.02.05-.02.11-.02.17H5c0-.06 0-.13-.02-.17-.2-1.17-.59-1.83-1.45-3.23-.2-.31-.42-.67-.67-1.11C2.44 6.78 2 5.65 2 5c0-2.2 2.02-4 4.5-4 1.22 0 2.36.42 3.22 1.19C10.55 2.94 11 3.94 11 5c0 .66-.44 1.78-.86 2.48zM4 14h5c-.23 1.14-1.3 2-2.5 2s-2.27-.86-2.5-2z" fill-rule="evenodd"></path></svg></span>æ¸©é¦¨æç¤º</div><div class="admonitionContent_BuS1"><ul>
<li class=""><strong>ä¿å­å¥½èªå·±çæ¿æ´»ç è·æ³¨åçè´¦å·å¯ç , è¥ä¸¢å¤±æ æ³æ¾ååæèªè´</strong></li>
<li class=""><strong>æ¬æç¨ä»åæ­£å¸¸æ­¥éª¤æ¼ç¤º, æ ¹æ®æç¨æä½åºç°é®é¢ä¼åèç³»ä½ çåå®¶è§£å³</strong></li>
<li class=""><strong>è¯·ä»ç»éè¯»ææåå®¹ä¸æç¤º,éå°é®é¢å°è¯åèªå·±è§£å³ (å¦åå© AI å·¥å·)</strong></li>
<li class=""><strong>æç¨å¯è½å·ææ¶ææ§,è¥ä¸éç¨è¯·åæ¶èç³»æ</strong></li>
</ul></div></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="status"><strong>èåç¶æ</strong><a aria-label="statusçç´æ¥é¾æ¥" class="hash-link" href="#status" title="statusçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="custom-link-card-container"><ul>
<li class=""><a class="" href="https://guide.maoruanx.com/home/state" rel="noopener noreferrer" target="_blank">ðèåç¶æ</a></li>
</ul></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="condition"><strong>å¿å¤ç¯å¢</strong><a aria-label="conditionçç´æ¥é¾æ¥" class="hash-link" href="#condition" title="conditionçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="environment-unified"><div class="environment-unified__heading">ä½¿ç¨åæ£æ¥</div><ol>
<li class=""><a class="" href="https://guide.maoruanx.com/misc/win/systemprotection" rel="noopener noreferrer" target="_blank"><strong>å³é­ææææ¯è½¯ä»¶</strong></a> <strong>(å¦ç¡®è®¤å·²å³å¹²åè¯·æ è§) /</strong> <strong><span class="text-blue"><code>å³é­CE ç­è°è¯è½¯ä»¶</code></span></strong></li>
<li class=""><strong><span class="text-blue"><code>å¸è½½è¾è®¯ACEåä½å¼</code></span></strong> <strong>(å¡å¿å¸è½½,å¸è½½åééå¯çµè,å¦ææ¨ä¸ç©è¾è®¯æ¸¸ææçµèä¸­æ²¡æACEåä½å¼åæ è§æ­¤æ¡),</strong> <a class="" href="https://guide.maoruanx.com/misc/win/ace" rel="noopener noreferrer" target="_blank"><strong>ç¹å»æ¥çå¸è½½è¾è®¯ACEåä½å¼æç¨</strong></a></li>
<li class=""><a class="" href="https://guide.maoruanx.com/misc/win/kernel" rel="noopener noreferrer" target="_blank"><strong>å³é­Windowsåæ ¸éç¦»</strong></a></li>
<li class=""><strong>å®è£</strong> <a class="" href="https://shark.lanzn.com/b0izso9af" rel="noopener noreferrer" target="_blank"><strong>è¿è¡åºåé</strong></a> <strong>(ä¸è½½ - è¿è¡ - ä¸è·¯ç»§ç»­ - èå¿ç­å¾å åéå³å¯,è¥æ¾å®è£è¿è¯·æ è§)</strong></li>
<li class=""><strong>è¿è¡ä¸æ¬¡</strong> <a class="" href="https://guide.maoruanx.com/misc/win/protection" rel="noopener noreferrer" target="_blank"><strong>æäººèæ¬</strong></a> <strong>(è¥æ¾è¿è¡è¿è¯·æ è§)</strong></li>
</ol><div class="environment-unified__foot">è¯·ä»¥æ¬é¡µè¦æ±ä¸ºåï¼ä¸åèåçå¿å¤ç¯å¢å¯è½ä¸åã</div></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="download"><strong>ä¸è½½</strong><a aria-label="downloadçç´æ¥é¾æ¥" class="hash-link" href="#download" title="downloadçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="theme-admonition theme-admonition-info admonition_xJq3 alert alert--info"><div class="admonitionHeading_Gvgb"><span class="admonitionIcon_Rf37"><svg viewbox="0 0 14 16"><path d="M7 2.3c3.14 0 5.7 2.56 5.7 5.7s-2.56 5.7-5.7 5.7A5.71 5.71 0 0 1 1.3 8c0-3.14 2.56-5.7 5.7-5.7zM7 1C3.14 1 0 4.14 0 8s3.14 7 7 7 7-3.14 7-7-3.14-7-7-7zm1 3H6v5h2V4zm0 6H6v2h2v-2z" fill-rule="evenodd"></path></svg></span>å°è´´å£«</div><div class="admonitionContent_BuS1"><p><strong>æ°¸è¿å»æä¸ä¸ªå¥½ä¹ æ¯:ä¸è½½ä»»ä½ç¨åºä¸è¦ä¸å°å« ä¸­æ/ä¸­æç¬¦å·/å¥æªå­ç¬¦ çæä»¶å¤¹ä¸­,è¿å¯è½å¯¼è´é¨åç¨åºè¿è¡ä¸äº;å¹¶å»ºè®®å°åä¸ªç¨åº/åç¼©åæ¾å¥åç¬çæä»¶å¤¹ä¸­,é²æ­¢é¨åç¨åºéæ¾åºå¾å¤é²ææä»¶æè§£ååºå¤ªå¤æä»¶å½±åæ´æ´åº¦</strong></p></div></div>
<div class="custom-link-card-container"><p><a class="" href="https://xianing.lanzout.com/b00hs85rmj" rel="noopener noreferrer" target="_blank">Polaris - Download</a></p></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="injection"><strong>æ³¨å¥</strong><a aria-label="injectionçç´æ¥é¾æ¥" class="hash-link" href="#injection" title="injectionçç´æ¥é¾æ¥" translate="no">â</a></h2>
<p><strong><code>å³é® - ä»¥ç®¡çåèº«ä»½è¿è¡</code> Polaris å¯å¨å¨ (Polaris-ROBRUN.exe)ã</strong></p>
<p><strong>å¨å³ä¾§ <code>è´¦å·ææ</code> é¢æ¿çè¾å¥æ¡åç²è´´åå¼å¡å·, ç¹å» <code>ç»å½</code>ã</strong></p>
<p><strong>ç»å½åå¯éæ©ä»¥ä¸ä¸¤ç§æ¹å¼æ³¨å¥, ææç¸å:</strong></p>
<ol>
<li class=""><strong>æ¸¸æå¤å¯å¨ï¼æ¨èï¼</strong>: åæå¼å¹¶ç»å½å¯å¨å¨, å¯å¨å¨ä¼åå¨ <code>ç­å¾æ¸¸æ</code> æ­¥éª¤; æ­¤æ¶åå¯å¨æ¸¸æ, è¿å¥å±ååå¯å¨å¨ä¼èªå¨æ£æµå° <code>ROB RUN.exe</code> å¹¶å®ææ³¨å¥, æ éæå¨æä½ã</li>
<li class=""><strong>æ¸¸æåå¯å¨</strong>: åè¿å¥æ¸¸æ (è½çå°äººç©è§è²èµ°å¨), åæå¼å¹¶ç»å½å¯å¨å¨, å¯å¨å¨ä¼ç´æ¥æ£æµå°æ¸¸æè¿ç¨å¹¶ç«å³æ³¨å¥ã</li>
</ol>
<blockquote>
<p>ãéè¦æéã</p>
<p><strong>ä¸¤ç§æ¹å¼é½å¯ä»¥, ä¸éè¦å»æ"åå¼æ¸¸æ"ãæ¸¸æå¤æåæå¥½å¯å¨å¨, è¿å±åä¼èªå¨æ³¨å¥; è¥å¯å¨å¨åå¼ä¸æ¸¸æè¿è¿æªå¯å¨, å³ä¸è§ä¼ä¸ç´æ¾ç¤º <code>Waiting for ROB RUN.exe</code>, å±äºæ­£å¸¸ç­å¾ç¶æã</strong></p>
</blockquote>
<p><strong>ç»å½æåå, è§å¯å·¦ä¾§ <code>å¯å¨æµç¨</code> ç 6 ä¸ªæ­¥éª¤ä¾æ¬¡åç»¿, å³ä¸è§ç¶æä» <code>Waiting for ROB RUN.exe</code> åä¸ºå·²è¿æ¥, å³æ³¨å¥å®æã</strong></p>
<div style="text-align:center"><p><img alt="" class="img_ev3q" decoding="async" loading="lazy" src="https://pic1.imgdb.cn/i/0355yOZFTkDvuVV5vbX5J7.png"/>
<img alt="" class="img_ev3q" decoding="async" loading="lazy" src="https://pic1.imgdb.cn/i/0355yOgl8q9YZftgeCrniG.png"/></p></div>
<blockquote>
<p>ãéè¦æéã</p>
<ol>
<li class=""><strong>æªç»å½ä¸ä¼æ³¨å¥: è´¦å·ææç¶ææ¾ç¤º <code>æªç»å½</code> æ¶, åç»­æ­¥éª¤ä¸ä¼ç»§ç»­, è¯·åå®æåå¼å¡ç»å½</strong></li>
<li class=""><strong>æ¯æ¬¡å·æ°æºå¨ç ãææ´æ¢ UUID å, å¿é¡»éæ°è¾å¥å¡å¯ç»å½</strong>, å¦åä¼æç¤ºææå¤±æ</li>
<li class=""><strong>è¯·èªè¡ä¿ç®¡å¥½åå¼å¡å·ãæºå¨ç ãUUID ç­ææææä¿¡æ¯, è¯·å¿æ³é², ä¸¢å¤±ç¸å³æ°æ®å¯¼è´çä»»ä½åæèªè¡æ¿æ</strong></li>
<li class=""><strong>æ³¨å/ææå, ä½ è´¦æ·çè§£éæå½æ­¤è½¯ä»¶å¼åå¢éææ, ä¸ææ å³, è¯·ä¸¥æ ¼éµå®è§å; è¿åè½¯ä»¶è§åå¯¼è´çä»»ä½åæèªè¡æ¿æ</strong></li>
</ol>
</blockquote>
<p><strong>å¯å¨å¨åæ¯ä¸æ­¥é½åä¸º <code>å·²å°±ç»ª</code>ãå³ä¸è§æ¾ç¤ºå·²è¿æ¥, å³ä»£è¡¨æ³¨å¥å®æã</strong></p>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="hwid">æºå¨ç ä¸ UUID<a aria-label="æºå¨ç ä¸ UUIDçç´æ¥é¾æ¥" class="hash-link" href="#hwid" title="æºå¨ç ä¸ UUIDçç´æ¥é¾æ¥" translate="no">â</a></h2>
<p>å³ä¾§é¢æ¿æä¾ä¸¤ä¸ªä¸ç¡¬ä»¶ç»å®ç¸å³çåè½, æ¢æºãéè£ç³»ç»ææç¤ºç»å®ä¸ç¬¦æ¶ä½¿ç¨:</p>
<ul>
<li class=""><strong>æºå¨ç </strong>: æ¾ç¤ºå½åæºå¨ç  (å½¢å¦ <code>5562c7fb-5fee-c5f0-6187-00a65b4f4d8c4</code>), ç¹å» <code>å·æ°æºå¨ç </code> éæ°éé</li>
<li class=""><strong>UUID</strong>: æ¾ç¤º <code>MachineGuid</code> ä¸ <code>å·åºåå·</code>, ç¹å» <code>æ´æ¹ UUID</code> å¯æ´æ¢ç³»ç»æ è¯</li>
</ul>
<blockquote>
<p>ãéè¦æéã</p>
<p><strong>ä¿®æ¹æºå¨ç æ UUID å, å¿é¡»ç¹å» <code>ç»å½</code> éæ°ææ, å¦åèåä¸ä¼æ³¨å¥ã</strong></p>
<p><strong>æ¯ç¹å»ä¸æ¬¡ <code>å·æ°æºå¨ç </code>, æºå¨ç å°±ä¼åå, å¿é¡»éæ°è¾å¥å¡å¯ç»å½, ä¸è½æ²¿ç¨ä¹åçç»å½ç¶æã</strong></p>
<p><strong>ä¿®æ¹ UUID ä¼æ¹å¨ç³»ç»æ è¯, æä½åå»ºè®®ååå»ºç³»ç»è¿åç¹; é¢ç¹æ´æ¢å¯è½è§¦åé£æ§, éå¿è¦ä¸è¦æ¹å¨ã</strong></p>
</blockquote>
<p>åºé¨ <code>è¿è¡ä¿¡æ¯</code> é¢æ¿å¯ç¨æ¥ææ¥é®é¢:</p>
<table><thead><tr><th>é¡¹ç®</th><th>æ­£å¸¸ç¶æ</th><th>å¼å¸¸æ¶çå«ä¹</th></tr></thead><tbody><tr><td>å è½½ç®å½</td><td>å°±ç»ª</td><td>ç®å½æ æéææä»¶è¢«æ¦æª</td></tr><tr><td>èæå</td><td>å·²å³é­</td><td>æªå³ VBS / åå­å®æ´æ§, ç¯å¢æ£æµä¸éè¿</td></tr><tr><td>é©±å¨</td><td>å·²å°±ç»ª</td><td>é©±å¨å è½½å¤±è´¥, æ£æ¥ææ¯ä¸ç®¡çåæé</td></tr><tr><td>æ¸¸æè¿ç¨</td><td>å·²è¿æ¥</td><td>æ¸¸ææªå¯å¨æè¿ç¨åä¸ç¬¦</td></tr></tbody></table>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="fqa"><strong>å¦è¥æ³¨å¥å¤±è´¥</strong><a aria-label="fqaçç´æ¥é¾æ¥" class="hash-link" href="#fqa" title="fqaçç´æ¥é¾æ¥" translate="no">â</a></h2>
<blockquote>
<p><strong>æ¥çä»¥ä¸æç¨,æ³¨å¥æåæ è§æ­¤æ¡.</strong></p>
</blockquote>
<div class="custom-link-card-container"><p><a class="" href="https://guide.maoruanx.com/injecterror" rel="noopener noreferrer" target="_blank">â ï¸ æ³¨å¥å¤±è´¥ææ¸¸æéªéè§£å³</a></p></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="shortcut-key"><strong>ä½¿ç¨</strong><a aria-label="shortcut-keyçç´æ¥é¾æ¥" class="hash-link" href="#shortcut-key" title="shortcut-keyçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="theme-tabs-container tabs-container tabList__CuJ"><ul aria-orientation="horizontal" class="tabs" role="tablist"><li aria-selected="true" class="tabs__item tabItem_LNqP tabs__item--active" role="tab" tabindex="0">å°é®ç</li></ul><div class="margin-top--md"><div class="tabItem_Ymn6" role="tabpanel"><p><strong><code>INS</code> å¼åº/éèèå</strong></p><p><strong><code>é¼ æ </code> ç¹å»æä½</strong></p></div></div></div></div></article>