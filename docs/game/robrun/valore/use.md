---
sidebar_position: 1
title: éè¦å¯ç¨ JavaScript
slug: /game/robrun/valore/use
---

<article><div class="theme-doc-markdown markdown"><header><h1>Valore ä½¿ç¨æç¨</h1></header>
<p><strong><span class="text-grey">Valore èåæ³¨åãä¸è½½åä½¿ç¨è¯¦ç»æç¨</span></strong></p>
<!-- -->
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="preface"><strong>åè¨</strong><a aria-label="prefaceçç´æ¥é¾æ¥" class="hash-link" href="#preface" title="prefaceçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="theme-admonition theme-admonition-tip admonition_xJq3 alert alert--success"><div class="admonitionHeading_Gvgb"><span class="admonitionIcon_Rf37"><svg viewbox="0 0 12 16"><path d="M6.5 0C3.48 0 1 2.19 1 5c0 .92.55 2.25 1 3 1.34 2.25 1.78 2.78 2 4v1h5v-1c.22-1.22.66-1.75 2-4 .45-.75 1-2.08 1-3 0-2.81-2.48-5-5.5-5zm3.64 7.48c-.25.44-.47.8-.67 1.11-.86 1.41-1.25 2.06-1.45 3.23-.02.05-.02.11-.02.17H5c0-.06 0-.13-.02-.17-.2-1.17-.59-1.83-1.45-3.23-.2-.31-.42-.67-.67-1.11C2.44 6.78 2 5.65 2 5c0-2.2 2.02-4 4.5-4 1.22 0 2.36.42 3.22 1.19C10.55 2.94 11 3.94 11 5c0 .66-.44 1.78-.86 2.48zM4 14h5c-.23 1.14-1.3 2-2.5 2s-2.27-.86-2.5-2z" fill-rule="evenodd"></path></svg></span>æ¸©é¦¨æç¤º</div><div class="admonitionContent_BuS1"><ul>
<li class=""><strong>ä¿å­å¥½èªå·±çæ¿æ´»ç è·æ³¨åçè´¦å·å¯ç , è¥ä¸¢å¤±æ æ³æ¾ååæèªè´</strong></li>
<li class=""><strong>æ¬æç¨ä»åæ­£å¸¸æ­¥éª¤æ¼ç¤º, æ ¹æ®æç¨æä½åºç°é®é¢ä¼åèç³»ä½ çåå®¶è§£å³</strong></li>
<li class=""><strong>è¯·ä»ç»éè¯»ææåå®¹ä¸æç¤º,éå°é®é¢å°è¯åèªå·±è§£å³ (å¦åå© AI å·¥å·)</strong></li>
<li class=""><strong>æç¨å¯è½å·ææ¶ææ§,è¥ä¸éç¨è¯·åæ¶èç³»æ</strong></li>
</ul></div></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="detection"><strong>ç¡¬ä»¶æ£æµ</strong><a aria-label="detectionçç´æ¥é¾æ¥" class="hash-link" href="#detection" title="detectionçç´æ¥é¾æ¥" translate="no">â</a></h2>
<p><strong>ä»¥ä¸æ­¥éª¤æ¯å¨ä¸è¿è¡å¤ææä½/éè£çåæä¸å¯¹ä½ çç¡¬ä»¶åç³»ç»è¯ä¼°çæ¹æ¡,å¦ä¸æ»¡è¶³å¯éæ©æ¾å¼ææå¨è§£å³</strong></p>
<p><strong>1.æä¸ <span class="text-blue"><code>win+r</code></span> å¹¶è¾å¥ <span class="text-blue"><code>winver</code></span> åè½¦,ä»¥ä¸æ¯å¯ç¨ç³»ç»<!-- -->:Win<!-- --> 10 ä» 22H2 / Win 11 22H2 åä»¥ä¸ (å¦ä¸æ¯,ç¹å«æ³ç©çå¯æ³åæ³éè£ç³»ç»,æ U çå°±å¯ä»¥è½»æ¾æå®)</strong></p>
<div style="text-align:center"><p><img alt="" class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/034tPF4mcSDNuiQm9iutmn.png"/></p><p><img alt="" class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/034tPUyWqW4u3gmyYCAFgo.png"/></p></div>
<p><strong>2.ç¡®ä¿ <span class="text-blue"><code>BIOS</code></span> ä¸º <span class="text-blue"><code>UEFI</code></span> æ¨¡å¼,é¼ æ ç§»è³<span class="text-blue"><code>ä¸æ¹ä»£ç åå³ä¾§</code></span> ,ç¹å» <span class="text-blue"><code>å¤å¶å°åªè´´æ¿</code></span></strong></p>
<div class="language-powershell codeBlockContainer_Ckt0 theme-code-block" style="--prism-color:#393A34;--prism-background-color:#f6f8fa"><div class="codeBlockContent_QJqH"><pre class="prism-code language-powershell codeBlock_bY9V thin-scrollbar" style="color:#393A34;background-color:#f6f8fa" tabindex="0"><code class="codeBlockLines_e6Vv"><div class="token-line" style="color:#393A34"><span class="token plain">$env:firmware_type</span><br/></div></code></pre></div></div>
<p><strong>å³é® ç¹å»å±å¹å·¦ä¸è§ Windows å¼å§èå - ç¹å» <span class="text-blue"><code>ç»ç«¯ç®¡çå(Windows PowerShell [ç®¡çå])</code></span>,å³é®ç¹å»é»è²çªå£ - åæä¸åè½¦,ç¡®ä¿ä¸º UEFI (å¦ä¸æ¯,å¯éè£ç³»ç»æä½¿ç¨å·¥å·è½¬,å¯åè è¿é (å»ºè®®æä¸ª U ç + å¤ä»½å¥½éè¦æ°æ®)</strong></p>
<div style="text-align:center"><p><img alt="" class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/034tPV3UOX1qD8Xp1Eq0d4.png"/></p><p><img alt="" class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/034tPUBnvyS0hqRfynrMQj.jpg"/></p></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="status"><strong>èåç¶æ</strong><a aria-label="statusçç´æ¥é¾æ¥" class="hash-link" href="#status" title="statusçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="custom-link-card-container"><ul>
<li class=""><a class="" href="https://guide.maoruanx.com/home/state" rel="noopener noreferrer" target="_blank">ðèåç¶æ</a></li>
</ul></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="condition"><strong>å¿å¤ç¯å¢</strong><a aria-label="conditionçç´æ¥é¾æ¥" class="hash-link" href="#condition" title="conditionçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="environment-unified"><div class="environment-unified__heading">ä½¿ç¨åæ£æ¥</div><ol>
<li class=""><strong>ç¡®ä¿å·²ç¦ç¨å®å¨å¯å¨,</strong> <a href="/misc/win/disable-secure-boot" rel="noopener noreferrer" target="_blank"><strong>ç¹å»æ¥çæ¹æ³</strong></a></li>
<li class=""><strong>å°æ¸¸æçªå£æ¨¡å¼æåè®¾ç½®ä¸º<span class="text-green"><code>æ è¾¹æ¡/çªå£åæ¨¡å¼</code></span></strong></li>
<li class=""><a class="" href="https://guide.maoruanx.com/misc/win/systemprotection" rel="noopener noreferrer" target="_blank"><strong>å³é­ææææ¯è½¯ä»¶</strong></a> <strong>(å¦ç¡®è®¤å·²å³å¹²åè¯·æ è§) /</strong> <strong><span class="text-blue"><code>å³é­CE ç­è°è¯è½¯ä»¶</code></span></strong></li>
<li class=""><a class="" href="https://guide.maoruanx.com/misc/win/kernel" rel="noopener noreferrer" target="_blank"><strong>å³é­Windowsåæ ¸éç¦»</strong></a></li>
<li class=""><strong>å®è£</strong> <a class="" href="https://shark.lanzn.com/b0izso9af" rel="noopener noreferrer" target="_blank"><strong>è¿è¡åºåé</strong></a> <strong>(ä¸è½½ - è¿è¡ - ä¸è·¯ç»§ç»­ - èå¿ç­å¾å åéå³å¯,è¥æ¾å®è£è¿è¯·æ è§)</strong></li>
<li class=""><strong>è¿è¡ä¸æ¬¡</strong> <a class="" href="https://guide.maoruanx.com/misc/win/protection" rel="noopener noreferrer" target="_blank"><strong>æäººèæ¬</strong></a> <strong>(è¥æ¾è¿è¡è¿è¯·æ è§)</strong></li>
</ol><div class="environment-unified__foot">è¯·ä»¥æ¬é¡µè¦æ±ä¸ºåï¼ä¸åèåçå¿å¤ç¯å¢å¯è½ä¸åã</div></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="download"><strong>ä¸è½½</strong><a aria-label="downloadçç´æ¥é¾æ¥" class="hash-link" href="#download" title="downloadçç´æ¥é¾æ¥" translate="no">â</a></h2>
<div class="theme-admonition theme-admonition-info admonition_xJq3 alert alert--info"><div class="admonitionHeading_Gvgb"><span class="admonitionIcon_Rf37"><svg viewbox="0 0 14 16"><path d="M7 2.3c3.14 0 5.7 2.56 5.7 5.7s-2.56 5.7-5.7 5.7A5.71 5.71 0 0 1 1.3 8c0-3.14 2.56-5.7 5.7-5.7zM7 1C3.14 1 0 4.14 0 8s3.14 7 7 7 7-3.14 7-7-3.14-7-7-7zm1 3H6v5h2V4zm0 6H6v2h2v-2z" fill-rule="evenodd"></path></svg></span>å°è´´å£«</div><div class="admonitionContent_BuS1"><p><strong>æ°¸è¿å»æä¸ä¸ªå¥½ä¹ æ¯:ä¸è½½ä»»ä½ç¨åºä¸è¦ä¸å°å« ä¸­æ/ä¸­æç¬¦å·/å¥æªå­ç¬¦ çæä»¶å¤¹ä¸­,è¿å¯è½å¯¼è´é¨åç¨åºè¿è¡ä¸äº;å¹¶å»ºè®®å°åä¸ªç¨åº/åç¼©åæ¾å¥åç¬çæä»¶å¤¹ä¸­,é²æ­¢é¨åç¨åºéæ¾åºå¾å¤é²ææä»¶æè§£ååºå¤ªå¤æä»¶å½±åæ´æ´åº¦</strong></p></div></div>
<div class="custom-link-card-container"><p><a class="" href="https://valoresolutions.xyz/download" rel="noopener noreferrer" target="_blank">Valoreå®æ¹å¯å¨å¨ä¸è½½</a></p></div>
<hr/>
<h2 class="anchor anchorTargetStickyNavbar_Vzrq" id="injection"><strong>å è½½</strong><a aria-label="injectionçç´æ¥é¾æ¥" class="hash-link" href="#injection" title="injectionçç´æ¥é¾æ¥" translate="no">â</a></h2>
<p><strong>åå¯¹çæä¸è½½ç<span class="text-blue"><code>å®è£ç¨åº</code></span></strong> <strong><span class="text-blue"><code>å³é®</code></span></strong> <strong>-</strong> <strong><span class="text-blue"><code>ä»¥ç®¡çåèº«ä»½è¿è¡</code></span></strong></p>
<div style="text-align:center"><p><img alt="" class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJI7pPpp0GEEphDOjR.png"/></p></div>
<p><strong>æ ¹æ®å¾ç¤ºå®æå®è£</strong></p>
<div style="text-align:center"><p><img alt=" " class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJHpzPgbhzzZU6ynLq.png"/></p></div>
<div style="text-align:center"><p><img alt=" " class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJIqljrGdpLGXKLTN2.png"/></p></div>
<div style="text-align:center"><p><img alt=" " class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJIwQIjLFT6aBXEAST.png"/></p></div>
<div style="text-align:center"><p><img alt=" " class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJI2NHbNvzhSkGbjBs.png"/></p></div>
<div style="text-align:center"><p><img alt=" " class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJIqZj3I1XWbmfmiI4.png"/></p></div>
<div style="text-align:center"><p><img alt=" " class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJIn9xkqjLd8ATjoqO.png"/></p></div>
<div style="text-align:center"><p><img alt=" " class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJKGzRv0tedTiDY3wA.png"/></p></div>
<div style="text-align:center"><p><img alt=" " class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJJa6IAU7TkzS3JCak.png"/></p></div>
<div style="text-align:center"><p><img alt=" " class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJK2xBBMPCRK2rvm2h.png"/></p></div>
<p><strong>ç¡®ä¿ä½ çSteamå·²ç»ç»éå¹¶å¤äºåå°ååå¼ä¸æ¹æç¨</strong></p>
<div style="text-align:center"><p><img alt=" " class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJSmeLILHorshMSwCs.png"/></p></div>
<div style="text-align:center"><p><img alt=" " class="img_ev3q" decoding="async" loading="lazy" src="https://docs.menu.wiki/media-original/035JBJTk0oBqYB8Pg0NPYO.png"/></p></div>
<p><strong>éè¿Valoreæåå¯å¨æ¸¸æä»£è¡¨å®æ</strong></p></div></article>