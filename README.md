import tkinter as tk

BG = "#10131c"
PANEL = "#191e2b"
CELL = "#242b3b"
CELL_HOVER = "#2d3649"
TEXT = "#f3f5fb"
MUTED = "#929bb0"
X_COLOR = "#ff6b81"
O_COLOR = "#56cfe1"
WIN_COLOR = "#39445b"


class TicTacToe:
    def __init__(self, root):
        self.root = root
        self.root.title("Tic Tac Toe")
        self.root.geometry("520x740")
        self.root.resizable(False, False)
        self.root.configure(bg=BG)
        self.root.protocol("WM_DELETE_WINDOW", self.exit_game)
        self.root.bind("<Escape>", self.exit_game)

        self.board = [""] * 9
        self.turn = "X"
        self.game_over = False
        self.scores = {"X": 0, "O": 0, "D": 0}
        self.cells = []

        self.make_header()
        self.make_scoreboard()
        self.make_board()
        self.make_footer()

    def make_header(self):
        top = tk.Frame(self.root, bg=BG)
        top.pack(fill="x", padx=38, pady=(30, 18))

        tk.Label(
            top,
            text="TIC TAC TOE",
            font=("Segoe UI", 26, "bold"),
            fg=TEXT,
            bg=BG
        ).pack()

        self.status = tk.Label(
            top,
            text="Player X, make your move",
            font=("Segoe UI", 11),
            fg=MUTED,
            bg=BG
        )
        self.status.pack(pady=(5, 0))

    def make_scoreboard(self):
        scores = tk.Frame(self.root, bg=PANEL, padx=15, pady=14)
        scores.pack(fill="x", padx=38)

        self.x_score = self.score_box(scores, "PLAYER X", X_COLOR, 0)
        self.draw_score = self.score_box(scores, "DRAWS", MUTED, 1)
        self.o_score = self.score_box(scores, "PLAYER O", O_COLOR, 2)

    def score_box(self, parent, title, color, column):
        box = tk.Frame(parent, bg=PANEL)
        box.grid(row=0, column=column, sticky="nsew")
        parent.grid_columnconfigure(column, weight=1)

        tk.Label(
            box,
            text=title,
            font=("Segoe UI", 9, "bold"),
            fg=color,
            bg=PANEL
        ).pack()

        number = tk.Label(
            box,
            text="0",
            font=("Segoe UI", 19, "bold"),
            fg=TEXT,
            bg=PANEL
        )
        number.pack(pady=(2, 0))
        return number

    def make_board(self):
        self.canvas = tk.Canvas(
            self.root,
            width=444,
            height=444,
            bg=BG,
            highlightthickness=0
        )
        self.canvas.pack(pady=25)

        size = 136
        gap = 12

        for i in range(9):
            row, col = divmod(i, 3)
            x1 = col * (size + gap) + 6
            y1 = row * (size + gap) + 6
            x2 = x1 + size
            y2 = y1 + size
            tag = f"cell{i}"
            shape = self.rounded_rect(x1, y1, x2, y2, 18, CELL, tag)
            self.cells.append(shape)
            self.canvas.tag_bind(tag, "<Button-1>", lambda e, n=i: self.play(n))
            self.canvas.tag_bind(tag, "<Enter>", lambda e, n=i: self.hover(n, True))
            self.canvas.tag_bind(tag, "<Leave>", lambda e, n=i: self.hover(n, False))

    def rounded_rect(self, x1, y1, x2, y2, radius, color, tag):
        points = [
            x1 + radius, y1, x2 - radius, y1,
            x2, y1, x2, y1 + radius,
            x2, y2 - radius, x2, y2,
            x2 - radius, y2, x1 + radius, y2,
            x1, y2, x1, y2 - radius,
            x1, y1 + radius, x1, y1
        ]
        return self.canvas.create_polygon(
            points,
            smooth=True,
            splinesteps=30,
            fill=color,
            outline="",
            tags=tag
        )

    def hover(self, index, active):
        if self.board[index] or self.game_over:
            return
        self.canvas.itemconfig(self.cells[index], fill=CELL_HOVER if active else CELL)
        self.root.configure(cursor="hand2" if active else "")

    def play(self, index):
        if self.board[index] or self.game_over:
            return

        self.board[index] = self.turn
        self.draw_mark(index, self.turn)
        result = self.check_game()

        if result:
            self.finish_game(result)
            return

        self.turn = "O" if self.turn == "X" else "X"
        color = X_COLOR if self.turn == "X" else O_COLOR
        self.status.config(text=f"Player {self.turn}, make your move", fg=color)

    def draw_mark(self, index, mark):
        row, col = divmod(index, 3)
        cx = col * 148 + 74
        cy = row * 148 + 74

        if mark == "X":
            self.canvas.create_line(
                cx - 29, cy - 29, cx + 29, cy + 29,
                fill=X_COLOR, width=10, capstyle=tk.ROUND
            )
            self.canvas.create_line(
                cx + 29, cy - 29, cx - 29, cy + 29,
                fill=X_COLOR, width=10, capstyle=tk.ROUND
            )
        else:
            self.canvas.create_oval(
                cx - 34, cy - 34, cx + 34, cy + 34,
                outline=O_COLOR, width=10
            )

    def check_game(self):
        lines = [
            (0, 1, 2), (3, 4, 5), (6, 7, 8),
            (0, 3, 6), (1, 4, 7), (2, 5, 8),
            (0, 4, 8), (2, 4, 6)
        ]

        for line in lines:
            a, b, c = line
            if self.board[a] and self.board[a] == self.board[b] == self.board[c]:
                return self.board[a], line

        if all(self.board):
            return "D", ()
        return None

    def finish_game(self, result):
        winner, line = result
        self.game_over = True
        self.root.configure(cursor="")

        if winner == "D":
            self.scores["D"] += 1
            self.status.config(text="That was a draw", fg=MUTED)
        else:
            self.scores[winner] += 1
            color = X_COLOR if winner == "X" else O_COLOR
            self.status.config(text=f"Player {winner} wins!", fg=color)
            for index in line:
                self.canvas.itemconfig(self.cells[index], fill=WIN_COLOR)

        self.update_scores()
        self.new_round_btn.config(
            text="PLAY AGAIN",
            bg=X_COLOR if winner == "X" else O_COLOR if winner == "O" else CELL_HOVER
        )

    def update_scores(self):
        self.x_score.config(text=self.scores["X"])
        self.o_score.config(text=self.scores["O"])
        self.draw_score.config(text=self.scores["D"])

    def make_footer(self):
        footer = tk.Frame(self.root, bg=BG)
        footer.pack(fill="x", padx=38)

        self.new_round_btn = tk.Button(
            footer,
            text="NEW ROUND",
            command=self.new_round,
            font=("Segoe UI", 10, "bold"),
            fg=TEXT,
            bg=CELL_HOVER,
            activeforeground=TEXT,
            activebackground="#3b465c",
            relief="flat",
            bd=0,
            cursor="hand2",
            padx=23,
            pady=11
        )
        self.new_round_btn.pack(side="left")

        reset = tk.Button(
            footer,
            text="RESET SCORE",
            command=self.reset_score,
            font=("Segoe UI", 10, "bold"),
            fg=MUTED,
            bg=BG,
            activeforeground=TEXT,
            activebackground=BG,
            relief="flat",
            bd=0,
            cursor="hand2",
            padx=10,
            pady=11
        )
        exit_btn = tk.Button(
            footer,
            text="EXIT",
            command=self.exit_game,
            font=("Segoe UI", 10, "bold"),
            fg=X_COLOR,
            bg=BG,
            activeforeground=TEXT,
            activebackground=BG,
            relief="flat",
            bd=0,
            cursor="hand2",
            padx=10,
            pady=11
        )
        exit_btn.pack(side="right")
        reset.pack(side="right", padx=(0, 8))

    def new_round(self):
        self.board = [""] * 9
        self.turn = "X"
        self.game_over = False
        self.canvas.delete("all")
        self.cells.clear()
        self.make_board_again()
        self.status.config(text="Player X, make your move", fg=MUTED)
        self.new_round_btn.config(text="NEW ROUND", bg=CELL_HOVER)

    def make_board_again(self):
        size = 136
        gap = 12

        for i in range(9):
            row, col = divmod(i, 3)
            x1 = col * (size + gap) + 6
            y1 = row * (size + gap) + 6
            x2 = x1 + size
            y2 = y1 + size
            tag = f"cell{i}"
            shape = self.rounded_rect(x1, y1, x2, y2, 18, CELL, tag)
            self.cells.append(shape)
            self.canvas.tag_bind(tag, "<Button-1>", lambda e, n=i: self.play(n))
            self.canvas.tag_bind(tag, "<Enter>", lambda e, n=i: self.hover(n, True))
            self.canvas.tag_bind(tag, "<Leave>", lambda e, n=i: self.hover(n, False))

    def reset_score(self):
        self.scores = {"X": 0, "O": 0, "D": 0}
        self.update_scores()
        self.new_round()

    def exit_game(self, event=None):
        self.root.destroy()


root = tk.Tk()
game = TicTacToe(root)
root.mainloop()

