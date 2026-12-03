(function () {
  if (location.hostname !== 'sploop.io' && !location.hostname.endsWith('.sploop.io')) return;
  if (document.documentElement.hasAttribute('data-stretch-43')) return;
  document.documentElement.setAttribute('data-stretch-43', '1');

  const VERSION = '1.2.0';

  const base = document.createElement('style');
  base.textContent = 'html,body{margin:0!important;padding:0!important;overflow:hidden!important;background:#000!important;touch-action:none!important;user-select:none!important;-webkit-user-select:none!important;-webkit-tap-highlight-color:transparent!important}';
  document.documentElement.appendChild(base);

  function stretch() {
    const canvases = document.querySelectorAll('canvas');
    let best = null;
    let bestArea = 0;
    canvases.forEach(function (c) {
      const r = c.getBoundingClientRect();
      const area = r.width * r.height;
      if (area > bestArea) {
        bestArea = area;
        best = c;
      }
    });
    if (!best) return;

    const s = best.style;
    s.setProperty('position', 'fixed', 'important');
    s.setProperty('left', '0', 'important');
    s.setProperty('top', '0', 'important');
    s.setProperty('width', '100vw', 'important');
    s.setProperty('height', '100vh', 'important');
    s.setProperty('max-width', 'none', 'important');
    s.setProperty('max-height', 'none', 'important');
    s.setProperty('margin', '0', 'important');
    s.setProperty('object-fit', 'fill', 'important');
    s.setProperty('touch-action', 'none', 'important');
    s.setProperty('z-index', '2147483646', 'important');
  }

  let lastTouchEnd = 0;
  document.addEventListener('touchend', function (e) {
    const now = Date.now();
    if (now - lastTouchEnd < 350) e.preventDefault();
    lastTouchEnd = now;
  }, { capture: true, passive: false });

  document.addEventListener('dblclick', function (e) {
    e.preventDefault();
  }, true);

  const GESTURES = ['pointerdown', 'keydown', 'touchend'];

  function enterFullscreen() {
    const el = document.documentElement;
    const req = el.requestFullscreen || el.webkitRequestFullscreen;
    if (!req || document.fullscreenElement) return;
    try {
      const p = req.call(el);
      if (p && p.catch) p.catch(function () {});
    } catch (e) {}
  }

  function onFirstGesture(e) {
    if (e && (e.key === 'F11' || e.key === 'Escape')) return;
    GESTURES.forEach(function (t) {
      document.removeEventListener(t, onFirstGesture, true);
    });
    enterFullscreen();
  }

  GESTURES.forEach(function (t) {
    document.addEventListener(t, onFirstGesture, true);
  });

  stretch();
  setInterval(stretch, 500);

  console.log('[stretch-43] v' + VERSION + ': растяжка 4:3, запрет зума тапом, полный экран по первому нажатию');
})();
