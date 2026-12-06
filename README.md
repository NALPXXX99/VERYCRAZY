[코드1-확인.html](https://github.com/user-attachments/files/35940226/1-.html)
# VERYCRAZY
CODE 1
<!doctype html><html lang="ko"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>매크로봇 코드1 확인</title><style>body{font-family:system-ui,sans-serif;background:#f7fafc;color:#203247;max-width:420px;margin:7vh auto;padding:16px}main{border:1px solid #d9e2ed;background:#fff;border-radius:16px;padding:25px;text-align:center}h1{font-size:20px}#code{font-size:44px;font-weight:750;letter-spacing:2px;margin:22px 0}#remaining{color:#66788d}button{background:#e9f2fc;border:1px solid #afc5dc;padding:12px 18px;border-radius:9px;font-size:15px}small{color:#66788d}</style></head><body><main><h1>매크로봇 코드1 확인</h1><p>시간 기반 코드 · 1분마다 변경</p><div id="code" aria-live="polite">계산 중</div><div id="remaining"></div><p><button id="copy">현재 코드 복사</button></p><small>PC·아이폰의 현재 시각을 기준으로 계산합니다. 인터넷 연결은 필요하지 않습니다.<br>매크로봇에서 ‘시간 기반 4자리’를 선택했을 때만 이 코드가 일치합니다.</small></main><script>
// Same offline algorithm in PC, iPhone and code1-viewer.html. Not cryptographically secure.
(function(root){
  function makeCode(ms=Date.now()) {
    const slot=String(Math.floor(ms/60000));
    const input='MACROBOT-CODE1-OFFLINE-V1|'+slot;
    let h=2166136261;
    for(let i=0;i<input.length;i++){
      h=Math.imul(h^input.charCodeAt(i),16777619)>>>0;
    }
    h^=h>>>16;h=Math.imul(h,0x7feb352d)>>>0;
    h^=h>>>15;h=Math.imul(h,0x846ca68b)>>>0;h^=h>>>16;h>>>=0;
    return '시편'+String(h%10000).padStart(4,'0');
  }
  root.MACRO_TIME_CODE=Object.freeze({makeCode});
})(globalThis);

const code=document.getElementById('code'),remaining=document.getElementById('remaining');function tick(){const ms=Date.now();code.textContent=MACRO_TIME_CODE.makeCode(ms);remaining.textContent='다음 코드까지 '+Math.ceil((60000-ms%60000)/1000)+'초';}tick();setInterval(tick,250);document.getElementById('copy').addEventListener('click',()=>navigator.clipboard?.writeText(code.textContent).then(()=>{},()=>prompt('코드를 복사하세요',code.textContent))||prompt('코드를 복사하세요',code.textContent));</script></body></html>
