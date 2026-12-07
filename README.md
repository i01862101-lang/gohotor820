# мир 2д
2D мир где надо общаться с игроками и играть
<script>
/* ---------- УПРАВЛЕНИЕ С ГЕЙМПАДА ---------- */
let gamepadIndex = null;

window.addEventListener("gamepadconnected", (e) => {
  gamepadIndex = e.gamepad.index;
  console.log("Геймпад подключён:", e.gamepad.id);
  if (typeof addChat === "function") addChat("sys", "🎮 Геймпад подключён: " + e.gamepad.id);
});

window.addEventListener("gamepaddisconnected", () => {
  gamepadIndex = null;
  if (typeof addChat === "function") addChat("sys", "🎮 Геймпад отключён");
});

function pollGamepad() {
  if (gamepadIndex === null) return;
  const gp = navigator.getGamepads()[gamepadIndex];
  if (!gp) return;

  // левый стик — движение
  const dead = 0.25;
  let ax = gp.axes[0] || 0;
  let ay = gp.axes[1] || 0;
  if (Math.abs(ax) < dead) ax = 0;
  if (Math.abs(ay) < dead) ay = 0;

  // крестовина (кнопки 12-15)
  if (gp.buttons[12] && gp.buttons[12].pressed) ay = -1;
  if (gp.buttons[13] && gp.buttons[13].pressed) ay = 1;
  if (gp.buttons[14] && gp.buttons[14].pressed) ax = -1;
  if (gp.buttons[15] && gp.buttons[15].pressed) ax = 1;

  // передаём в существующую систему движения
  if (typeof joy !== "undefined") {
    joy.dx = ax;
    joy.dy = ay;
  }

  // кнопка A (0) — открыть чат
  if (gp.buttons[0] && gp.buttons[0].pressed && !window._padA) {
    window._padA = true;
    if (typeof toggleChat === "function") toggleChat();
  }
  if (gp.buttons[0] && !gp.buttons[0].pressed) window._padA = false;

  // кнопка B (1) — меню постройки
  if (gp.buttons[1] && gp.buttons[1].pressed && !window._padB) {
    window._padB = true;
    if (typeof toggleBuild === "function") toggleBuild();
  }
  if (gp.buttons[1] && !gp.buttons[1].pressed) window._padB = false;

  // кнопка X (2) — поставить дом, Y (3) — дерево
  if (gp.buttons[2] && gp.buttons[2].pressed && !window._padX) {
    window._padX = true;
    if (typeof place === "function") place("house");
  }
  if (gp.buttons[2] && !gp.buttons[2].pressed) window._padX = false;

  if (gp.buttons[3] && gp.buttons[3].pressed && !window._padY) {
    window._padY = true;
    if (typeof place === "function") place("tree");
  }
  if (gp.buttons[3] && !gp.buttons[3].pressed) window._padY = false;

  requestAnimationFrame(pollGamepad);
}
requestAnimationFrame(pollGamepad);
</script>
