Index · HTML

<!doctype html><html lang="ru"><head><meta charset="utf-8"><title>3D-викторина: история и информатика</title>

<meta name="claude:search" content="3D-викторина по новейшей истории и информатике. Вопросы появляются на вращающейся карточке, каждый правильный ответ даёт 1 балл.">

<meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-capable" content="yes"><meta name="theme-color" content="#1f6f8b">

<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><style>

:root{--bg:#dfe9f2;--ink:#10243a;--card:#fff;--edge:#1f6f8b;--ok:#1e8c5a;--no:#c23b4e;color-scheme:light;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}

@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0d1b2a;--ink:#e8f1f8;--card:#172d44;--edge:#4fb3c9;color-scheme:dark}}

:root[data-theme=dark]{--bg:#0d1b2a;--ink:#e8f1f8;--card:#172d44;--edge:#4fb3c9;color-scheme:dark}

*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.4 system-ui,sans-serif;min-height:100vh}

main{min-height:100vh;max-width:640px;margin:auto;padding:16px;perspective:1100px}h1{font:700 1.7rem Georgia,serif}

.top{display:flex;justify-content:space-between;font-weight:700;margin-bottom:12px}

.card{background:var(--card);border-radius:18px;padding:20px;border:2px solid var(--edge);box-shadow:0 12px 0 var(--edge),0 30px 40px #0004;transform-style:preserve-3d;animation:in .5s}

@keyframes in{from{transform:rotateY(-90deg)}}

.card p{transform:translateZ(28px);font:700 1.2rem/1.35 Georgia,serif;margin:0 0 20px}

button{display:block;width:100%;margin:0 0 14px;padding:12px 14px;text-align:left;font:inherit;color:var(--ink);background:var(--card);border:2px solid var(--edge);border-radius:12px;box-shadow:0 5px 0 var(--edge);cursor:pointer;transform:translateZ(18px);transition:transform .1s}

button:active{transform:translateY(5px);box-shadow:none}button:focus-visible{outline:3px solid var(--ink)}button:disabled{cursor:default;color:var(--ink)}

.ok,.no{color:#fff!important}.ok{background:var(--ok)}.no{background:var(--no)}

@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}

</style></head><body><main id="m"></main><script>

const S={'Новейшая история':[["1.

