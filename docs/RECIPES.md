# RECIPES — проверенные код-рецепты

Всё ниже либо работало в FIELD·5, либо собрано из подтверждённых источников (MDN, IQ, three).
Пометки: `[подт]` — подтверждено источником, `[закл]` — вывод из практики.

---

## R1. Каркас WebGL2-сцены + динамическое разрешение

`src/lib/lab/glkit.ts` даёт полноэкранный треугольник без буферов (`gl_VertexID`), один общий
вершинный шейдер и DPR-кап 2. Сцена целиком живёт во фрагментном шейдере.

```ts
import { createFullscreenGL } from '@/lib/lab/glkit'

const FRAG = /* glsl */`
uniform vec2  uRes;
uniform float uTime;
uniform vec2  uMouse;

void main() {
  vec2 uv = (2.0 * gl_FragCoord.xy - uRes) / uRes.y;
  // ... сцена ...
  outColor = vec4(uv * 0.5 + 0.5, 0.5 + 0.5 * sin(uTime), 1.0);
}
`

export function createScene(canvas: HTMLCanvasElement) {
  const g = createFullscreenGL(canvas)
  if (!g) return null            // WebGL2 нет — деградируем

  const prog = g.program(FRAG)
  const uRes = prog.u('uRes')
  const uTime = prog.u('uTime')
  const uMouse = prog.u('uMouse')

  let raf = 0, t0 = performance.now(), scale = 1, ema = 1 / 60
  let mx = 0.5, my = 0.5

  const onMove = (e: PointerEvent) => {
    const r = canvas.getBoundingClientRect()
    mx = (e.clientX - r.left) / r.width
    my = 1 - (e.clientY - r.top) / r.height
  }
  canvas.addEventListener('pointermove', onMove)

  const frame = (now: number) => {
    raf = requestAnimationFrame(frame)
    const dt = Math.min(Math.max((now - t0) / 1000, 0), 1 / 20)  // P10
    t0 = now

    // --- динамическое разрешение: потолок большей стороны буфера ---
    ema = ema * 0.9 + dt * 0.1
    if (ema > 0.020) scale = Math.max(0.5, scale - 0.02)   // тяжело → уменьшаем
    else if (ema < 0.014) scale = Math.min(1.0, scale + 0.01) // легко → возвращаем
    const { width, height } = g.resize(Math.round(2048 * scale))

    prog.use()
    g.gl.uniform2f(uRes, width, height)
    g.gl.uniform1f(uTime, now / 1000)
    g.gl.uniform2f(uMouse, mx, my)
    g.gl.drawArrays(g.gl.TRIANGLES, 0, 3)
  }

  return {
    start() { if (!raf) { t0 = performance.now(); raf = requestAnimationFrame(frame) } },
    stop() { cancelAnimationFrame(raf); raf = 0 },
    destroy() {
      cancelAnimationFrame(raf); raf = 0
      canvas.removeEventListener('pointermove', onMove)
      g.dispose()               // WEBGL_lose_context — сразу освобождает GPU
    },
  }
}
```

> `g.resize(maxDim)` ограничивает **большую сторону** буфера. `2048 * scale` — простой способ
> управлять качеством, не трогая DPR вручную.

---

## R2. Raymarch-скелет (SDF по канону IQ)

Точные примитивы — из «distance functions» IQ (сниппеты под MIT). Неточные SDF из интернета
**не брать**: у IQ — L2-норма, у большинства копий — приближение с дырками.

```glsl
// --- примитивы ---
float sdSphere(vec3 p, float r) { return length(p) - r; }

float sdBox(vec3 p, vec3 b) {
  vec3 q = abs(p) - b;
  return length(max(q, 0.0)) + min(max(q.x, max(q.y, q.z)), 0.0);
}

float sdTorus(vec3 p, vec2 t) {
  vec2 q = vec2(length(p.xz) - t.x, p.y);
  return length(q) - t.y;
}

// «слипание» форм — главный приём органики
float smin(float a, float b, float k) {
  float h = clamp(0.5 + 0.5 * (b - a) / k, 0.0, 1.0);
  return mix(b, a, h) - k * h * (1.0 - h);
}

// --- сцена: доменное повторение по Z + вариация высоты по хешу ---
float map(vec3 p) {
  float cell = 6.0;
  vec3 q = p;
  q.z = mod(q.z + cell * 0.5, cell) - cell * 0.5;
  float id = floor((p.z + cell * 0.5) / cell);
  float h = fract(sin(id * 12.9898) * 43758.5453);
  return sdBox(q, vec3(0.6, 1.5 + h * 2.0, 0.35));
}

// --- нормаль: центральные разности (не передние!) ---
vec3 calcNormal(vec3 p) {
  const vec2 e = vec2(0.001, -0.001);
  return normalize(
    e.xyy * map(p + e.xyy) + e.yyx * map(p + e.yyx) +
    e.yxy * map(p + e.yxy) + e.xxx * map(p + e.xxx));
}

// --- мягкая тень (IQ) ---
float softShadow(vec3 ro, vec3 rd) {
  float res = 1.0, t = 0.02;
  for (int i = 0; i < 48; i++) {
    float h = map(ro + rd * t);
    res = min(res, 8.0 * h / t);
    t += clamp(h, 0.01, 0.25);
    if (res < 0.005 || t > 12.0) break;
  }
  return clamp(res, 0.0, 1.0);
}

float hash21(vec2 p) {
  return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453);
}

void main() {
  vec2 uv = (2.0 * gl_FragCoord.xy - uRes) / uRes.y;
  vec3 ro = vec3(0.0, 0.5, uTime * 1.5);
  vec3 rd = normalize(vec3(uv, 1.6));

  float t = 0.0;
  for (int i = 0; i < 96; i++) {
    float d = map(ro + rd * t);
    if (d < 0.0008 * t || t > 40.0) break;
    t += d;
  }

  vec3 p = ro + rd * t;
  vec3 n = calcNormal(p);
  vec3 sun = normalize(vec3(0.6, 0.8, -0.3));

  float diff = max(dot(n, sun), 0.0);
  float ao = clamp(map(p + n * 0.3) / 0.3, 0.0, 1.0);  // мультисэмпл-AO (дёшево)
  float sh = softShadow(p + n * 0.02, sun);

  vec3 col = vec3(0.06) * (0.15 + diff * sh * vec3(1.0, 0.75, 0.5)) * ao;

  // туман со «сходимостью к углям»
  float fog = 1.0 - exp(-0.09 * t * t);
  col = mix(col, vec3(0.35, 0.12, 0.05), fog);

  // ACES-тонмаппинг + дизеринг против бандинга
  col = (col * (2.51 * col + 0.03)) / (col * (2.43 * col + 0.59) + 0.14);
  col += (hash21(gl_FragCoord.xy) - 0.5) / 255.0;

  outColor = vec4(pow(col, vec3(1.0 / 2.2)), 1.0);
}
```

---

## R3. Web Audio: разблокировка → синтез → реверб → анализатор

Ноль аудиофайлов. Всё — осцилляторы, фильтры, LFO и **синтетический impulse response**.

```ts
let ctx: AudioContext | null = null
let master!: GainNode
let analyser!: AnalyserNode
let reverb!: ConvolverNode

/** Вызывать ТОЛЬКО из обработчика жеста (P5). */
function unlock() {
  if (!ctx) {
    ctx = new AudioContext()
    master = ctx.createGain(); master.gain.value = 0.8
    analyser = ctx.createAnalyser()
    analyser.fftSize = 1024
    analyser.smoothingTimeConstant = 0.8
    reverb = ctx.createConvolver()
    reverb.buffer = makeImpulse(ctx, 2.4, 2.8)   // [закл] синтетический IR

    const wet = ctx.createGain(); wet.gain.value = 0.35
    reverb.connect(wet).connect(master)
    master.connect(analyser)          // analyser не требует выхода (P7)
    master.connect(ctx.destination)
  }
  if (ctx.state === 'suspended') ctx.resume()
}

/** Импульсный отклик: шум с экспоненциальным затуханием. */
function makeImpulse(ac: AudioContext, seconds: number, decay: number) {
  const rate = ac.sampleRate
  const len = Math.floor(rate * seconds)
  const buf = ac.createBuffer(2, len, rate)
  for (let ch = 0; ch < 2; ch++) {
    const d = buf.getChannelData(ch)
    for (let i = 0; i < len; i++) {
      d[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / len, decay)
    }
  }
  return buf
}

/** Голос: осциллятор → огибающая → панорама → (сухо + реверб). */
function pluck(freq: number, when = 0, pan = 0, dur = 1.2) {
  if (!ctx) return
  const t = ctx.currentTime + when
  const osc = ctx.createOscillator()
  osc.type = 'triangle'
  osc.frequency.setValueAtTime(freq, t)

  const env = ctx.createGain()
  env.gain.setValueAtTime(0, t)
  env.gain.linearRampToValueAtTime(0.25, t + 0.01)
  env.gain.exponentialRampToValueAtTime(0.0001, t + dur)

  const p = ctx.createStereoPanner()
  p.pan.value = pan

  osc.connect(env).connect(p)
  p.connect(master)      // сухой сигнал
  p.connect(reverb)      // посыл в реверб (глубина = позиция в сцене)
  osc.start(t)
  osc.stop(t + dur + 0.05)
}

/** FFT → uniform-ы шейдера / пульсация растений. */
function spectrum() {
  const bins = new Uint8Array(analyser.frequencyBinCount)
  analyser.getByteFrequencyData(bins)
  return bins   // 0..255; бас — низкие индексы, «мерцание» — верхние
}
```

**Музыкальность** `[закл]`: сетка 92 BPM, пентатоника ля-минор, цикл из 4 аккордов,
евклидовы ритмы для перкуссии. Позиция объекта в сцене = панорама и уровень посыла в реверб.

---

## R4. Физика глифов на Canvas 2D (кинетическая типографика)

Порядок работ, который сошёлся:

```
1. measureText() → для каждого глифа { advance, width, ascent, descent }
2. OffscreenCanvas-атлас: рисуем глифы, читаем getImageData → альфа-маска
3. Сэмпл альфы с шагом 3–4 px → массив точек-«пикселей» глифа
4. Каждая точка: verlet-интегратор + пружина к «дому» (исходная позиция)
5. Солвер: broad-phase AABB → узкая фаза; 2–4 субшага на кадр
6. Sleeping: суммарная энергия ниже порога N кадров → тело замораживается
7. Рендер: drawImage из атласа по позициям точек (не fillText!)
```

```ts
// verlet-точка
p.x += (p.x - p.px) * damping + ax * dt * dt
p.px = prevX
// пружина к дому
ax = (home.x - p.x) * stiffness
```

**Почему не Matter.js** `[закл]`: готовый движок даёт прямоугольники, а нужны именно
*формы глифов* + связи-ткань. Matter.js изучен как эталон (sleeping, restitution, broad-phase),
но движок свой — это часть эксперимента.

**Покажи разрыв ткани:** связи рвутся при |Δ| > порога, и это надо *видно* — короткая
вспышка в месте разрыва работает лучше, чем физически честное «медленное расползание».

---

## R5. Процедурная генерация

Всё детерминировано: **форма = f(seed)**, seed = f(история/параметры). Один и тот же seed —
одна и та же картина, на любом устройстве и в любой сессии.

```ts
// mulberry32 — есть в src/lib/lab/math.ts
const rnd = mulberry32(1847)

// value noise + fbm (3–5 октав) — «облачные» поля
const n = valueNoise2D(x * 0.01, y * 0.01, 4)

// curl noise: бездивергентное поле = ротор функции тока
// v = (∂ψ/∂y, -∂ψ/∂x), производные — центральными разностями
const e = 0.01
const vx = (noise(x, y + e) - noise(x, y - e)) / (2 * e)
const vy = -(noise(x + e, y) - noise(x - e, y)) / (2 * e)
```

**L-система** (растения, кровеносные системы): алфавит + продукции + аксиома; строка
переписывается параллельно, потом транслируется в геометрию черепашьей графикой
`[подт — Wikipedia «L-system»]`.

**Формулы, которых нет в источниках** (использовать как общеизвестные, `[закл]`):
- Суперформула Гилиса: `r(φ) = (|cos(mφ/4)/a|^n2 + |sin(mφ/4)/b|^n3)^(-1/n1)`
- Гироид: `sin x·cos y + sin y·cos z + sin z·cos x = 0`

---

## R6. Lifecycle canvas-сцены в React

Главное правило: **всё императивное — внутри `useEffect`, и там же полный teardown**.

```tsx
'use client'

import { useEffect, useRef } from 'react'
import { useDemoLoop } from '@/lib/lab/useDemoLoop'
import type { DemoModule, DemoInstance } from '@/lib/lab/types'

export function DemoCard({ demo, reduced }: { demo: DemoModule; reduced: boolean }) {
  const ref = useRef<HTMLCanvasElement>(null)
  const instRef = useRef<DemoInstance | null>(null)
  const loop = useDemoLoop((t, dt) => instRef.current?.frame(t, dt), { reduced })

  useEffect(() => {
    const canvas = ref.current
    if (!canvas) return
    const inst = demo.create(canvas, {}, { reduced })
    instRef.current = inst

    const ro = new ResizeObserver(() => inst.resize?.())
    ro.observe(canvas)

    // рендер только когда карточка в вьюпорте
    const io = new IntersectionObserver(([e]) => {
      if (e.isIntersecting) loop.start()
      else loop.stop()
    })
    io.observe(canvas)

    return () => {
      ro.disconnect()
      io.disconnect()
      loop.stop()
      inst.destroy()      // ровно один раз
      instRef.current = null
    }
  }, [demo, loop, reduced])

  return <canvas ref={ref} className="h-full w-full" />
}
```

**Чеклист teardown:** cancelAnimationFrame → removeEventListener → disconnect обсерверов →
`gl.dispose()` / `close()` аудио → обнулить ссылки. После unmount в консоли не должно быть
ни одного сообщения.

---

## R7. Hash-роутер одностраничного «мира»

Один маршрут `/`, сцены переключаются хэшем — не нужен сервер, не мигает страница,
работает back/forward. Полный код — `src/lib/router.ts`.

```ts
function parseHash(hash: string): RouteSlug {
  const raw = hash.replace(/^#\/?/, '').split(/[/?]/)[0] ?? ''
  const slug = raw.trim() as RouteSlug
  return KNOWN_ROUTES.includes(slug) ? slug : ''
}

export function useHashRoute() {
  const [route, setRoute] = useState<RouteSlug>(() =>
    typeof window === 'undefined' ? '' : parseHash(window.location.hash))
  useEffect(() => {
    const onHash = () => setRoute(parseHash(window.location.hash))
    onHash()
    window.addEventListener('hashchange', onHash)
    return () => window.removeEventListener('hashchange', onHash)
  }, [])
  return { route, navigate: navigateTo }
}
```

Тяжёлые сцены — `next/dynamic` с `ssr: false` **внутри client-компонента** (P2).

---

## R8. Персистентность с лимитами и деградацией

Паттерн «whispers» Bruno Simon `[подт]`: максимум N записей, одна на пользователя, короткий
текст, новые вытесняют старые, при офлайн-сервере — изящная деградация.

```ts
// скользящий rate-limit в памяти (src/lib/rate-limit.ts)
const buckets = new Map<string, number[]>()
export function allow(key: string, limit = 5, windowMs = 60_000) {
  const now = Date.now()
  const arr = (buckets.get(key) ?? []).filter((t) => now - t < windowMs)
  if (arr.length >= limit) return false
  arr.push(now)
  buckets.set(key, arr)
  return true
}
```

```ts
// клиент: оптимистичный апдейт + поллинг + офлайн-деградация
async function mutate(payload: Mutation) {
  const rollback = snapshot()
  applyLocally(payload)                 // сразу рисуем — пользователь не ждёт
  try {
    const res = await fetch('/api/organism', {
      method: 'POST', headers: { 'content-type': 'application/json' },
      body: JSON.stringify(payload),
    })
    if (!res.ok) throw new Error(String(res.status))
  } catch {
    restore(rollback)                   // откатываем молча
    setOffline(true)                    // и показываем «сервер недоступен»
  }
}
```

**Экономика внимания** `[закл]`: энергия начисляется за присутствие и движение курсора,
тратится на действия. Это режет спам лучше любой капчи и выглядит как геймплей.

---

## R9. Свежие API: когда можно, когда нельзя

| API | Статус | Вердикт |
|---|---|---|
| OffscreenCanvas | Baseline **high** (27.09.2025) | Можно: рендер в Worker, transferable `[подт]` |
| View Transitions (одно-документные) | Baseline **low** (14.10.2025) | Можно как enhancement для хаб-переходов `[подт]` |
| Web Animations API | Baseline **high** (16.03.2023) | Можно; в iOS Safari нет composite modes `[подт]` |
| CSS scroll-driven animations | «not Baseline», Chrome 115+ | Только enhancement, `animation-timeline` отдельным свойством (P14) |
| WebXR | limited, за флагами в FF/Safari | **Не планировать** как функцию `[подт]` |
| WebGPU | не Baseline (FF 160, Safari — флаги) | Только прогрессивное улучшение через TSL `[подт]` |
| WebAssembly 3.0 | релиз 09.2025 | Не требуется `[подт]` |

---

## R10. Производительность тяжёлой сцены: 6 рычагов

По убыванию эффекта `[закл — эмпирика FIELD·5]`:

1. **Динамическое разрешение** — самый дешёвый и самый заметный рычаг (0.5–1.0 по EMA кадра).
2. **SDF bounding volumes + binary-search raycasting** — приёмы IQ, режут число шагов реймарча.
3. **DPR-кап 2** — выше двух рендерить бессмысленно, глаз не видит, GPU платит.
4. **Пауза вне вьюпорта** — `IntersectionObserver` + `document.hidden` (P10, P11).
5. **Тумблер качества** — как у Bruno Simon (Low/High). Пользователь простит, если сам выбрал.
6. **Шаги реймарча по плотности** — 48/64/96 с переключателем; на слабых GPU 48 выглядит почти так же.
