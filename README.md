"""Цифровой цветок из 0 и 1 и дождь из сердечек.

Запуск:  python flower_binary.py
Клик мышью: салют из сердечек.  Пробел: заново.  Esc: выход.
Нужен только стандартный Python (tkinter).
Если тормозит, уменьшите DETAIL (например, до 0.6).
"""
import math
import random
import time
import tkinter as tk

W, H = 900, 750
CX, CY = W // 2, 310
BG = "#05010f"
FPS = 120  # цель; реальная частота зависит от компьютера
DETAIL = 0.8  # количество фрагментов: 0.6 меньше, 1.4 больше
BIT_FONT = "Courier"


def mix(c1, c2, t):
    a = [int(c1[i:i + 2], 16) for i in (1, 3, 5)]
    b = [int(c2[i:i + 2], 16) for i in (1, 3, 5)]
    return "#%02x%02x%02x" % tuple(round(x + (y - x) * t) for x, y in zip(a, b))


def ease(t):
    t = max(0.0, min(1.0, t))
    return t * t * (3 - 2 * t)


def stem_x(u):
    return CX + math.sin(u * math.pi) * 35


class Bit:
    """Одна цифра на холсте."""

    def __init__(self, canvas, color, size, tags=()):
        self.canvas = canvas
        self.color = color
        self.item = canvas.create_text(-50, -50, text=random.choice("01"), fill=color,
                                       font=(BIT_FONT, -size, "bold"), tags=tags)

    def place(self, x, y):
        self.canvas.coords(self.item, x, y)

    def glitch(self):
        """Меняет цифру и иногда вспыхивает белым."""
        color = mix(self.color, "#ffffff", 0.8) if random.random() < 0.15 else self.color
        self.canvas.itemconfig(self.item, text=random.choice("01"), fill=color)


class Flower:
    # (лепестки, длина, ширина, цвет основания, цвет края, задержка, сдвиг, цифр на лепесток)
    LAYERS = [
        (12, 215, 46, "#4815a8", "#4cc9f0", 0.0, 0.00, 78),
        (11, 170, 43, "#7209b7", "#e56bff", 0.6, 0.29, 66),
        (9, 128, 40, "#b5006e", "#ff6fb5", 1.2, 0.10, 54),
        (7, 88, 34, "#ff2e63", "#ffc2d9", 1.8, 0.50, 40),
    ]

    def __init__(self, canvas):
        self.canvas = canvas
        self.stem, self.petals, self.core = [], [], []
        self.build_stem()
        self.build_petals()
        self.build_core()
        self.all = [b for b, *_ in self.stem + self.petals + self.core]
        self.frame = 0

    def build_stem(self):
        for i in range(int(230 * DETAIL)):
            u = random.random()
            bit = Bit(self.canvas, random.choice(["#1b9c5a", "#2ee67c", "#12724a"]), 12)
            x = stem_x(u) + random.uniform(-7, 7)
            self.stem.append((bit, x, H - u * (H - CY), u * 1.5))
        # два листа: края, прожилка и заливка
        for height, d in ((0.24, -1), (0.40, 1)):
            x0, y0 = stem_x(height), H - height * (H - CY)
            for i in range(int(170 * DETAIL)):
                u = random.random()
                v = random.choice([-1, 1, 0]) if i % 2 else random.uniform(-1, 1)
                half = math.sin(math.pi * u) * 36
                x = x0 + d * (u * 150 + v * half * 0.35)
                y = y0 - u * 75 + v * half * 0.9
                color = "#b7ffd0" if v == 0 else mix("#0f6b45", "#52ff9a", u)
                bit = Bit(self.canvas, color, 11)
                self.stem.append((bit, x, y, 0.8 + u * 1.2))

    def build_petals(self):
        for n, length, width, base, tip, delay, offset, count in self.LAYERS:
            for k in range(n):
                target = 2 * math.pi * k / n + offset
                total = int(count * DETAIL)
                for i in range(total):
                    if i < total * 0.6:  # контур лепестка
                        u = (i // 2 + 0.5) / (total * 0.3)
                        v = 1 if i % 2 else -1
                        color, size = mix(tip, "#ffffff", 0.15 * u), 12
                    else:  # заливка
                        u = random.random() ** 0.7
                        v = random.uniform(-0.75, 0.75)
                        color, size = mix(base, tip, u * 0.75), 10
                    u = min(u, 1.0)
                    side = math.sin(math.pi * u ** 0.85) * (0.55 + 0.45 * u) * v * width
                    bit = Bit(self.canvas, color, size)
                    self.petals.append((bit, target, u * length, side, delay))

    def build_core(self):
        total = int(150 * DETAIL)
        for i in range(total):  # спираль по золотому углу
            d = math.sqrt(i / total)
            color = mix("#fff6a8", "#ff8800", d)
            self.core.append((Bit(self.canvas, color, 11), d * 36, i * 2.39996))

    def update(self, t):
        self.frame += 1
        # пока растёт и раскрывается, двигаем всё; потом по половине за кадр
        step = 1 if t < 7 else 2
        first = self.frame % step

        for bit, x, y, born in self.stem[first::step]:
            if t >= born:
                bit.place(x + math.sin(t * 1.3 + y * 0.02) * 1.5, y)
            else:
                bit.place(-50, -50)

        bloom = t - 1.2
        sway = math.sin(t * 0.8) * 0.06
        appear = ease(bloom / 0.8)
        for bit, target, along, side, delay in self.petals[first::step]:
            if bloom <= 0:
                bit.place(-50, -50)
                continue
            p = ease((bloom - delay) / 3.0)
            size = (0.25 + 0.75 * p) * appear * (1 + 0.03 * math.sin(t * 2 - along * 0.03))
            diff = (target + math.pi * 1.5) % (2 * math.pi) - math.pi
            angle = -math.pi / 2 + diff * (0.12 + 0.88 * p) + sway
            ca, sa = math.cos(angle), math.sin(angle)
            a, s = along * size, side * size * (0.6 + 0.4 * p)
            bit.place(CX + ca * a - sa * s, CY + sa * a + ca * s)

        grow = ease(bloom / 3)
        for bit, d, angle in self.core:
            if bloom <= 0:
                bit.place(-50, -50)
            else:
                a = angle + t * 0.5
                bit.place(CX + d * grow * math.cos(a), CY + d * grow * math.sin(a))

        for bit in random.sample(self.all, len(self.all) // 40):
            bit.glitch()


class Heart:
    """Сердечко из цифр. Двигается целиком по своему тегу, это быстро."""

    SHAPE = [
        " 11 11 ",
        "1111111",
        "1111111",
        " 11111 ",
        "  111  ",
        "   1   ",
    ]
    SMALL = [
        " 1 1 ",
        "11111",
        " 111 ",
        "  1  ",
    ]
    COLORS = ["#ff2e63", "#ff5c8a", "#ff99ac", "#f72585", "#ff0a54"]
    count = 0

    def __init__(self, canvas, burst_at=None):
        Heart.count += 1
        self.canvas = canvas
        self.tag = "heart%d" % Heart.count
        self.burst = burst_at is not None
        depth = random.random()
        shape = self.SHAPE if depth > 0.7 else self.SMALL
        gap = 4 + depth * 3
        color = mix(BG, random.choice(self.COLORS), 0.45 + 0.55 * depth)
        self.x = random.uniform(0, W)
        self.y = random.uniform(-H, H * 0.9)
        self.vx, self.vy = 0.0, 35 + depth * 90  # пикселей в секунду
        if self.burst:
            self.x, self.y = burst_at
            a, speed = random.uniform(0, 2 * math.pi), random.uniform(60, 330)
            self.vx, self.vy = math.cos(a) * speed, math.sin(a) * speed - 90
        self.phase = random.uniform(0, 6.28)
        self.bits = []
        for row, line in enumerate(shape):
            for col, ch in enumerate(line):
                if ch == "1":
                    bit = Bit(canvas, color, int(gap + 4), tags=(self.tag,))
                    bit.place(self.x + (col - len(line) / 2) * gap,
                              self.y + (row - len(shape) / 2) * gap)
                    self.bits.append(bit)

    def update(self, t, dt):
        if self.burst:
            self.vy += 260 * dt
        dx = (self.vx + math.sin(t * 2 + self.phase) * 22) * dt
        dy = self.vy * dt
        self.x += dx
        self.y += dy
        if self.y > H + 40:
            if self.burst:
                self.canvas.delete(self.tag)
                return False
            new_x, new_y = random.uniform(0, W), random.uniform(-120, -30)
            dx, dy = dx + new_x - self.x, dy + new_y - self.y
            self.x, self.y = new_x, new_y
        self.canvas.move(self.tag, dx, dy)
        if random.random() < 0.15:
            random.choice(self.bits).glitch()
        return True


class Rain:
    """Фоновые столбики из 0 и 1, как в «Матрице»."""

    def __init__(self, canvas):
        self.canvas = canvas
        self.columns = []
        for i in range(int(36 * DETAIL)):
            tag = "rain%d" % i
            x = (i + 0.5) * W / int(36 * DETAIL)
            y = random.uniform(-H, H)
            length = random.randint(6, 14)
            for k in range(length):
                color = mix(BG, "#3a56d4", 0.12 + 0.55 * (k / length) ** 2)
                canvas.create_text(x, y + k * 15, text=random.choice("01"), fill=color,
                                   font=(BIT_FONT, -12), tags=(tag,))
            self.columns.append([tag, y, random.uniform(40, 110), length * 15])

    def update(self, dt):
        for col in self.columns:
            tag, y, speed, height = col
            dy = speed * dt
            if y + dy > H:
                dy = -(H + height)
            col[1] = y + dy
            self.canvas.move(tag, 0, dy)


class App:
    def __init__(self, root):
        self.root = root
        self.canvas = tk.Canvas(root, width=W, height=H, bg=BG, highlightthickness=0)
        self.canvas.pack()
        # порядок создания = порядок слоёв: фон, цветок, сердечки, надпись
        self.rain = Rain(self.canvas)
        total = int(65 * DETAIL)
        back = [Heart(self.canvas) for _ in range(total * 3 // 4)]  # позади цветка
        self.flower = Flower(self.canvas)
        self.hearts = back + [Heart(self.canvas) for _ in range(total - len(back))]
        self.title = self.canvas.create_text(W // 2, 42, text="", fill=BG,
                                             font=(BIT_FONT, 28, "bold"))
        self.t = 0.0
        self.last = time.perf_counter()
        self.canvas.bind("<Button-1>", self.on_click)
        root.bind("<space>", lambda e: setattr(self, "t", 0.0))
        root.bind("<Escape>", lambda e: root.destroy())
        self.tick()

    def on_click(self, event):
        self.hearts += [Heart(self.canvas, burst_at=(event.x, event.y)) for _ in range(18)]
        self.canvas.tag_raise(self.title)

    def tick(self):
        now = time.perf_counter()
        dt = min(now - self.last, 0.1)  # скорость не зависит от мощности компьютера
        self.last = now
        self.t += dt
        self.rain.update(dt)
        self.flower.update(self.t)
        self.hearts = [h for h in self.hearts if h.update(self.t, dt)]
        alpha = ease((self.t - 6) / 2)
        text = "♥  Для тебя ♥" if alpha > 0 else ""
        self.canvas.itemconfig(self.title, text=text, fill=mix(BG, "#ffc2d9", alpha))
        spent = (time.perf_counter() - now) * 1500
        self.root.after(max(1, int(1500 / FPS - 120)), self.tick)


if __name__ == "__main__":
    root = tk.Tk()
    root.title("Цифровой цветок ")
    root.resizable(False, False)
    App(root)
    root.mainloop()
