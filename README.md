# collectorimport json, math, os, random, pygame

pygame.init()
W, H = 650, 450
screen = pygame.display.set_mode((W, H))
pygame.display.set_caption("Coin Collector")
clock = pygame.time.Clock()

f_title = pygame.font.SysFont(None, 52)
f_big = pygame.font.SysFont(None, 72)
f_wasted = pygame.font.SysFont("georgia", 68, bold=True)
f_med = pygame.font.SysFont(None, 32)
f_small = pygame.font.SysFont(None, 24)
HS_FILE = "highscores.json"

def load_hs():
    s = {"EASY": 0, "MEDIUM": 0, "HARD": 0}
    if os.path.exists(HS_FILE):
        try:
            with open(HS_FILE, "r") as f: s.update(json.load(f))
        except Exception: pass
    return s

def save_hs(s):
    try:
        with open(HS_FILE, "w") as f: json.dump(s, f)
    except Exception: pass

DIFFS = {
    "EASY": {"spd": 3.0, "cnt": 1, "pspd": 5.5, "col": (80, 220, 120)},
    "MEDIUM": {"spd": 4.5, "cnt": 2, "pspd": 5.5, "col": (255, 200, 60)},
    "HARD": {"spd": 6.0, "cnt": 3, "pspd": 6.0, "col": (255, 75, 75)},
}

state, diff, hs, new_rec, timer, parts = "MENU", "MEDIUM", load_hs(), False, 0, []
px, py, prad, pspd, cx, cy, crad, pulse = W // 2, H // 2, 18, 5.5, 0, 0, 12, 0.0
enemies, erad, score = [], 15, 0
canvas = pygame.Surface((W, H))

def spawn_coin():
    while True:
        x, y = random.randint(35, W - 35), random.randint(55, H - 35)
        if math.hypot(x - px, y - py) > 80: return x, y

def add_parts(x, y, cols, cnt=25, smin=2, smax=7):
    for _ in range(cnt):
        a, s = random.uniform(0, 6.28), random.uniform(smin, smax)
        parts.append([x, y, math.cos(a) * s, math.sin(a) * s, random.randint(3, 7), random.choice(cols), random.randint(35, 65)])

def start_game(d):
    global state, diff, px, py, pspd, cx, cy, enemies, score, new_rec, timer
    diff, cfg = d, DIFFS[d]
    px, py, pspd, score, new_rec = W // 2, H // 2, cfg["pspd"], 0, False
    parts.clear()
    cx, cy = spawn_coin()
    enemies = []
    for _ in range(cfg["cnt"]):
        while True:
            ex, ey = random.randint(40, W - 40), random.randint(60, H - 40)
            if math.hypot(ex - px, ey - py) > 150: break
        a = random.uniform(0, 6.28)
        enemies.append([ex, ey, math.cos(a) * cfg["spd"], math.sin(a) * cfg["spd"]])
    timer, state = 75, "STARTING"

def draw_hud():
    pygame.draw.rect(canvas, (12, 12, 20), (0, 0, W, 45))
    pygame.draw.line(canvas, (45, 45, 65), (0, 45), (W, 45), 2)
    s1 = f_med.render(f"Score: {score}", True, (255, 255, 255))
    s2 = f_med.render(f"Best: {hs[diff]}", True, (255, 220, 0))
    s3 = f_med.render(f"Mode: {diff}", True, DIFFS[diff]["col"])
    canvas.blit(s1, (15, 12))
    canvas.blit(s2, (W // 2 - s2.get_width() // 2, 12))
    canvas.blit(s3, (W - s3.get_width() - 15, 12))

running = True
while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT: running = False
        if event.type == pygame.KEYDOWN:
            if state == "MENU":
                if event.key in (pygame.K_1, pygame.K_KP1): start_game("EASY")
                elif event.key in (pygame.K_2, pygame.K_KP2): start_game("MEDIUM")
                elif event.key in (pygame.K_3, pygame.K_KP3): start_game("HARD")
            elif state == "GAME_OVER":
                if event.key == pygame.K_SPACE: start_game(diff)
                elif event.key == pygame.K_m: state = "MENU"

    canvas.fill((18, 18, 28))
    for x in range(0, W, 40): pygame.draw.line(canvas, (28, 28, 42), (x, 0), (x, H))
    for y in range(0, H, 40): pygame.draw.line(canvas, (28, 28, 42), (0, y), (W, y))
    sx, sy = 0, 0

    if state == "MENU":
        t = f_title.render("COIN COLLECTOR", True, (0, 255, 160))
        sub = f_med.render("Select Difficulty:", True, (220, 220, 235))
        canvas.blit(t, (W // 2 - t.get_width() // 2, 65))
        canvas.blit(sub, (W // 2 - sub.get_width() // 2, 140))
        for txt, col, yp in [(f"[1] EASY (Best: {hs['EASY']})", (80, 220, 120), 195), (f"[2] MEDIUM (Best: {hs['MEDIUM']})", (255, 200, 60), 245), (f"[3] HARD (Best: {hs['HARD']})", (255, 75, 75), 295)]:
            s = f_med.render(txt, True, col)
            canvas.blit(s, (W // 2 - s.get_width() // 2, yp))
        h = f_small.render("Press 1, 2, or 3 to start  •  Move with Arrow Keys or WASD", True, (150, 150, 170))
        canvas.blit(h, (W // 2 - h.get_width() // 2, 375))

    elif state == "STARTING":
        timer -= 1
        prog = 1.0 - (timer / 75.0)
        pygame.draw.circle(canvas, (255, 220, 0), (int(cx), int(cy)), crad)
        for e in enemies: pygame.draw.circle(canvas, (255, 60, 60), (int(e[0]), int(e[1])), max(2, int(erad * min(1.0, prog * 1.5))))
        pygame.draw.circle(canvas, (0, 255, 160), (int(px), int(py)), int(120 * (1.0 - prog)) + prad, 3)
        pygame.draw.circle(canvas, (0, 255, 150), (int(px), int(py)), prad if prog > 0.7 else int(prad * min(1.15, prog * 1.6)))
        b = f_big.render("GET READY!" if prog < 0.65 else "GO!", True, (255, 220, 60) if prog < 0.65 else (0, 255, 150))
        canvas.blit(b, (W // 2 - b.get_width() // 2, H // 2 - 95))
        draw_hud()
        if timer <= 0:
            add_parts(px, py, [(0, 255, 150), (180, 255, 220)], 15)
            state = "PLAYING"

    elif state in ("PLAYING", "WASTED"):
        if state == "PLAYING":
            keys = pygame.key.get_pressed()
            if (keys[pygame.K_LEFT] or keys[pygame.K_a]) and px - prad > 0: px -= pspd
            if (keys[pygame.K_RIGHT] or keys[pygame.K_d]) and px + prad < W: px += pspd
            if (keys[pygame.K_UP] or keys[pygame.K_w]) and py - prad > 45: py -= pspd
            if (keys[pygame.K_DOWN] or keys[pygame.K_s]) and py + prad < H: py += pspd
            if math.hypot(px - cx, py - cy) < (prad + crad):
                score += 1
                add_parts(cx, cy, [(255, 220, 0), (255, 250, 180)], 10, 1, 4)
                cx, cy = spawn_coin()
                if score > hs[diff]: hs[diff], new_rec = score, True; save_hs(hs)
                if score % 5 == 0:
                    for e in enemies: e[2] *= 1.07; e[3] *= 1.07

        spd_mult = 0.2 if state == "WASTED" else 1.0
        for e in enemies:
            e[0] += e[2] * spd_mult; e[1] += e[3] * spd_mult
            if e[0] <= erad or e[0] >= W - erad: e[2] *= -1
            if e[1] <= 45 + erad or e[1] >= H - erad: e[3] *= -1
            if state == "PLAYING" and math.hypot(px - e[0], py - e[1]) < (prad + erad - 2):
                add_parts(px, py, [(0, 255, 150), (220, 40, 40), (255, 255, 255)], 35, 1.5, 6)
                timer, state = 110, "WASTED"

        pulse += 0.12
        pygame.draw.circle(canvas, (120, 100, 10), (int(cx), int(cy)), crad + int(math.sin(pulse) * 3) + 3)
        pygame.draw.circle(canvas, (255, 220, 0), (int(cx), int(cy)), crad)
        if state == "PLAYING": pygame.draw.circle(canvas, (0, 255, 150), (int(px), int(py)), prad)
        for e in enemies: pygame.draw.circle(canvas, (255, 60, 60), (int(e[0]), int(e[1])), erad)

        for p in parts[:]:
            p[0] += p[2] * spd_mult; p[1] += p[3] * spd_mult; p[2] *= 0.96; p[3] *= 0.96; p[6] -= 1
            if p[6] <= 0: parts.remove(p)
            else: pygame.draw.circle(canvas, p[5], (int(p[0]), int(p[1])), max(1, int(p[4] * (p[6] / 50))))
        draw_hud()

        if state == "WASTED":
            timer -= 1
            prog = 1.0 - (timer / 110.0)
            if prog < 0.18:
                st = int(10 * (1.0 - prog / 0.18))
                sx, sy = random.randint(-st, st), random.randint(-st, st)
            wash = pygame.Surface((W, H), pygame.SRCALPHA); wash.fill((35, 35, 40, min(155, int(prog * 260))))
            bar = pygame.Surface((W, 105), pygame.SRCALPHA); bar.fill((10, 10, 12, min(215, int(prog * 360))))
            canvas.blit(wash, (0, 0)); canvas.blit(bar, (0, H // 2 - 52))
            pygame.draw.line(canvas, (140, 30, 35), (0, H // 2 - 52), (W, H // 2 - 52), 2)
            pygame.draw.line(canvas, (140, 30, 35), (0, H // 2 + 53), (W, H // 2 + 53), 2)
            wm = f_wasted.render("WASTED", True, (205, 32, 38)); ws = f_wasted.render("WASTED", True, (0, 0, 0))
            tx, ty = W // 2 - wm.get_width() // 2, H // 2 - wm.get_height() // 2
            canvas.blit(ws, (tx + 4, ty + 4)); canvas.blit(wm, (tx, ty))
            if timer <= 0: state = "GAME_OVER"

    elif state == "GAME_OVER":
        pygame.draw.rect(canvas, (10, 10, 12), (0, 45, W, 95))
        pygame.draw.line(canvas, (140, 30, 35), (0, 45), (W, 45), 2); pygame.draw.line(canvas, (140, 30, 35), (0, 140), (W, 140), 2)
        wm = f_wasted.render("WASTED", True, (205, 32, 38)); ws = f_wasted.render("WASTED", True, (0, 0, 0))
        tx = W // 2 - wm.get_width() // 2
        canvas.blit(ws, (tx + 4, 58)); canvas.blit(wm, (tx, 54))
        if new_rec:
            rb = f_med.render("NEW HIGH SCORE!", True, (255, 220, 0))
            canvas.blit(rb, (W // 2 - rb.get_width() // 2, 165))
        for txt, col, yp in [(f"Score: {score}  |  {diff} Best: {hs[diff]}", (255, 255, 255), 215), ("Press [SPACE] to Respawn", (0, 255, 150), 285), ("Press [M] to Change Difficulty", (200, 200, 220), 330)]:
            s = f_med.render(txt, True, col)
            canvas.blit(s, (W // 2 - s.get_width() // 2, yp))

    screen.fill((10, 10, 16))
    screen.blit(canvas, (sx, sy))
    pygame.display.flip()
    clock.tick(60)
pygame.quit()



