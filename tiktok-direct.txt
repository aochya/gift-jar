// TikTok LIVE のイベントを、ブラウザから直接受け取る（自分のサーバーなし）
//   src=tikfinity … 配信するパソコンで動いている TikFinity（無料アプリ）から受け取る。ws://localhost:21213
//   src=euler     … Euler Stream に直接つなぐ。Euler Stream の API キーが必要
// どちらも、届いたものを {type, userId, nickname, avatar, likeCount, coins, count, giftImage, giftName, text} の形にそろえて onEvent に渡す。
// （ギフト瓶用の版: ギフトの画像と個数も渡す）
// 注意: どちらも非公式のしくみで、項目名は版によって違うことがあるので、いくつかの名前を順に見る（本物の配信で要確認）。
(function(){
  'use strict';
  const firstHttps = (...c) => { for (const x of c.flat(3)) if (typeof x === 'string' && /^https:\/\/[^\s"'<>()]+$/.test(x) && x.length < 800) return x; return undefined; };
  function who(d){
    const u = (d && typeof d.user === 'object' && d.user) || d || {};
    return {
      userId: String(u.uniqueId || d.uniqueId || u.displayId || u.userId || d.userId || u.id || '').slice(0, 40),
      nickname: String(u.nickname || d.nickname || u.uniqueId || d.uniqueId || '').slice(0, 40),
      avatar: firstHttps(d.profilePictureUrl, u.profilePictureUrl, u.profilePicture && (u.profilePicture.url || u.profilePicture.urls || u.profilePicture.urlList), u.avatarThumb && (u.avatarThumb.urlList || u.avatarThumb.url), u.avatarMedium && u.avatarMedium.urlList)
    };
  }
  // of several picture URLs, take the biggest: the original (tplv-obj) first, then the largest size written in the URL
  const bestImage = (...c) => {
    const all = c.flat(3).filter(x => typeof x === 'string' && /^https:\/\/[^\s"'<>()]+$/.test(x) && x.length < 800);
    const size = u => /~tplv-obj\./i.test(u) ? 1e6 : Math.max(0, ...[...u.matchAll(/(\d{2,4})[x:](\d{2,4})/g)].map(m => +m[1] * +m[2]));
    let best, bs = -1; for (const u of all){ const v = size(u); if (v > bs){ best = u; bs = v; } }
    return best;
  };
  const streaks = new Map();   // running streaks: userId|group|gift → {n, t}
  const num = v => { const n = Number(v); return Number.isFinite(n) ? n : 0; };
  // one event from either source, already reduced to a kind and its data
  function normalize(kind, d){
    if (!d || typeof d !== 'object') return null;
    const w = who(d); if (!w.userId) return null;
    if (kind === 'like') return {type: 'like', ...w, likeCount: Math.max(1, Math.floor(num(d.likeCount ?? d.count ?? 1)))};
    if (kind === 'gift'){
      const g = d.giftDetails || d.gift || {};
      const giftType = d.giftType ?? g.giftType ?? g.type;
      const per = num(d.diamondCount ?? g.diamondCount ?? g.diamond_count ?? (d.extendedGiftInfo && d.extendedGiftInfo.diamond_count));
      const rep = Math.max(1, Math.floor(num(d.repeatCount ?? d.comboCount ?? 1)));
      let count = rep;
      if (giftType === 1 || giftType === '1'){
        // a streak (まとめ投げ) sends its running total again and again: take only what is new,
        // so every gift is counted once, even when the last event never comes
        const key = w.userId + '|' + String(d.groupId ?? d.group_id ?? '') + '|' + String(d.giftId ?? g.id ?? d.giftName ?? g.name ?? '');
        const now = Date.now(), seen = streaks.get(key);
        const before = seen && now - seen.t < 30000 ? seen.n : 0;
        count = rep > before ? rep - before : (rep < before ? rep : 0);
        if (d.repeatEnd) streaks.delete(key); else streaks.set(key, {n: Math.max(rep, before), t: now});
        if (streaks.size > 500) streaks.delete(streaks.keys().next().value);
        if (count <= 0) return null;
      }
      const coins = Math.floor(per * count);
      const img = g.image || g.icon || d.image || {};
      const giftImage = bestImage(d.giftPictureUrl, g.giftPictureUrl, img.url_list, img.urlList, img.url, g.icon_url, d.giftImage);
      return coins > 0 ? {type: 'gift', ...w, coins, count, giftImage, giftId: String(d.giftId ?? g.id ?? '').slice(0, 20), giftName: String(d.giftName || g.giftName || g.name || '').slice(0, 30)} : null;
    }
    if (kind === 'chat') { const text = String(d.comment ?? d.content ?? '').slice(0, 100); return text ? {type: 'comment', ...w, text} : null; }
    if (kind === 'member') return {type: 'join', ...w};
    if (kind === 'follow') return {type: 'follow', ...w};
    if (kind === 'share') return {type: 'share', ...w};
    if (kind === 'social'){ const t = String(d.displayType || d.label || ''); return /follow/i.test(t) ? {type: 'follow', ...w} : /share/i.test(t) ? {type: 'share', ...w} : null; }
    return null;
  }
  const EULER_TYPES = {WebcastGiftMessage: 'gift', WebcastLikeMessage: 'like', WebcastChatMessage: 'chat', WebcastMemberMessage: 'member', WebcastSocialMessage: 'social'};
  const TF_TYPES = {gift: 'gift', like: 'like', chat: 'chat', member: 'member', follow: 'follow', share: 'share', social: 'social'};
  const okUser = u => /^[a-z0-9._]{2,24}$/.test(u);
  const okKey = k => /^[A-Za-z0-9_\-.:=+/]{8,300}$/.test(k);

  function connect(o){
    const onEvent = o.onEvent || (()=>{}), onStatus = o.onStatus || (()=>{});
    let ws = null, wait = 2000, stopped = false, timer = 0;
    function url(){
      if (o.src === 'euler'){
        if (!okUser(o.user)) return {error: 'TikTok のユーザー名が正しくありません'};
        if (!okKey(o.key || '')) return {error: 'Euler Stream のキーが入っていません'};
        return {url: 'wss://ws.eulerstream.com?uniqueId=' + encodeURIComponent(o.user) + '&apiKey=' + encodeURIComponent(o.key)};
      }
      const port = Math.min(65535, Math.max(1, parseInt(o.port, 10) || 21213));
      return {url: 'ws://localhost:' + port + '/'};
    }
    function retry(ms){ if (stopped) return; clearTimeout(timer); timer = setTimeout(open, ms ?? wait); wait = Math.min(60000, wait * 2); }
    function emit(kind, d){ try { const e = normalize(kind, d); if (e) onEvent(e); } catch (err) { console.warn(err); } }
    function open(){
      const u = url(); if (u.error){ onStatus('error', u.error); return; }
      onStatus('connecting');
      let opened = false;
      try { ws = new WebSocket(u.url); } catch (e) { onStatus('error', 'つなげませんでした'); return retry(); }
      ws.onopen = () => { opened = true; wait = 2000; onStatus(o.src === 'euler' ? 'live' : 'app'); };
      ws.onmessage = ev => {
        if (typeof ev.data !== 'string') return;
        let m; try { m = JSON.parse(ev.data); } catch { return; }
        if (o.src === 'euler'){
          const list = Array.isArray(m.messages) ? m.messages : [m];
          for (const x of list){ const k = x && EULER_TYPES[x.type]; if (k) emit(k, x.data); }
        } else if (m && typeof m.event === 'string'){
          const k = TF_TYPES[m.event]; if (k) emit(k, m.data);
          if (m.event === 'streamEnd') onStatus('offline');
        }
      };
      ws.onclose = ev => {
        if (stopped) return;
        if (o.src === 'euler'){
          if (ev.code === 4401){ onStatus('error', 'Euler Stream のキーが使えませんでした'); return retry(300000); }
          if (ev.code === 4404 || ev.code === 4005){ onStatus('offline'); return retry(60000); }
          if (ev.code === 4429){ onStatus('error', 'Euler Stream の無料の上限に届きました。しばらく待ちます'); return retry(300000); }
          onStatus(opened ? 'closed' : 'error', opened ? '' : 'Euler Stream につながりませんでした');
        } else onStatus(opened ? 'closed' : 'noapp');
        retry();
      };
    }
    open();
    return {close(){ stopped = true; clearTimeout(timer); try { ws && ws.close(); } catch {} }};
  }
  window.TikDirect = {connect, normalize};
})();
