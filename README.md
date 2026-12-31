# Kanon

**A chess engine in 494 bytes of C.** It handles castling, en passant, promotion, and check for both colors, and made no illegal moves in our tests.

As far as we know, this is the smallest C chess engine that passes full move-legality tests. The next smallest C engine we tested that passed the same suite is 1,326 bytes. If you know of a smaller one, open an issue with a link.

Seven larger variants build on the same core. Each adds one feature in as few bytes as possible. Beating random play costs 8 bytes more than the smallest version, and keeping the board between moves costs 135.

**[Kanon explained](https://piercehanlon.github.io/kanon/)** covers every engine section by section, with formatted code, pseudocode, and notes side by side. It also has an interactive test board. It is a single page without external files. Check out the link or download the repository and open `index.html` in a browser.

## The files

Every file is a complete engine. The number in its name is its size in bytes.

| File | Name | Bytes | What it does | Tier |
| --- | --- | ---: | --- | --- |
| `kanon-minus-494.c` | Kanon- | 494 | Random legal moves. Smallest variant. | Birdie |
| `kanon-g-502.c` | Kanon+G | 502 | Prefers captures and castling. Beats random play. | Birdie |
| `kanon-512.c` | Kanon | 512 | Original 512-byte version. Random legal moves. | Birdie |
| `kanon-b-629.c` | Kanon+B | 629 | Keeps the board between moves. Accepts moves instead of FEN. | Birdie |
| `kanon-plus-128-640.c` | Kanon+128 | 640 | 3-ply material evaluation. Plays the highest-scoring move. | Birdie |
| `kanon-plus-256-768.c` | Kanon+256 | 768 | 4-ply alpha-beta search, extended by recaptures on one square. | Birdie |
| `kanon-plus-512-1019.c` | Kanon+512 | 1,019 | 4 to 7 plies of iterative deepening with quiescence search. Strongest variant. | Birdie |
| `kanon-e-807.c` | Kanon+E | 807 | Keeps the board and reports checkmate, stalemate, threefold repetition, and the 50-move rule. | Eagle |

**Birdie** engines play every type of legal move and make no illegal moves. **Eagle** engines also detect and report the end of the game. The tier definitions and test suites come from [Chess Golf](https://www.chessgolf.org).

## Build

Requires GCC on 64-bit Linux. Tested with GCC 15.2 on x86-64. Clang rejects these files.

```sh
gcc -std=gnu89 -O2 -w -o kanon kanon-512.c
```

GCC warns about `gets` because it performs no bounds checking. Do not run these binaries on untrusted input.

## Play

Moves are written as two squares, such as `e2e4`. The engines take one of two kinds of input.

### Engines that read a position

Kanon-, Kanon+G, Kanon, Kanon+128, Kanon+256, and Kanon+512 read one [FEN](#reference) string per line and print one move for the side to move.

```sh
$ echo 'rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1' | ./kanon
b2b4
```

The random engines start their scan at a different point in each run, so your output may differ. These six engines keep no state between lines. If there is no legal move, Kanon+512 prints an empty line and the other five print nothing.

### Engines that keep the board

Kanon+B and Kanon+E begin in the starting position.

- Enter a move to play it on the board.
- Press Enter on an empty line to make the engine move for the side to move.
- Restart the program for a new game.

```text
$ ./kanon
e2e4            you play White
                empty line: the engine moves
h7h6            its move
g1f3
                empty line
g7g6
```

Enter castling as the king's move (`e1g1`), and add a letter for promotion (`e7e8q`).

Kanon+E also reports results when it is asked to move:

| Output | Meaning |
| --- | --- |
| `#` | The side to move is checkmated |
| `=` | Stalemate |
| `=h2h4` | Draw by repetition or the 50-move rule, followed by a move in case the game continues |

## Notation for special moves

- **Promotion:** `a7a8` without a letter means promotion to a queen.
- **Castling:** Kanon-, Kanon+G, Kanon, Kanon+128, and Kanon+256 print the king moving onto its own rook (`e1h1`, `e1a1`). Kanon+B, Kanon+E, and Kanon+512 print the king's destination (`e1g1`, `e1c1`).

## How well do they play?

Strength increases roughly with size. These are results of matches between the variants, not Elo ratings.

| Match | Games | Won | Lost | Drawn |
| --- | ---: | ---: | ---: | ---: |
| Kanon+G against random Kanon | 400 | 61 | 4 | 335 |
| Kanon+128 against random Kanon | 200 | 164 | 0 | 36 |
| Kanon+256 against Kanon+128 | 200 | 176 | 2 | 22 |
| Kanon+512 against Kanon+256 | 120 | 78 | 3 | 39 |

## How we tested

Each engine ran 304 test positions and 40 full games. All eight passed all 206 Par and Birdie tests, and Kanon+E also passed all 68 Eagle tests. An independent verifier checked every move again. It found no illegal moves and no moves after checkmate or stalemate.

Testing cannot rule out every edge case. If you find an illegal move, open an issue with the position.

## Why it exists

The original goal was a 512-byte C program that plays chess for both sides, with every special move. From there we tested how small the core could get and how many bytes each additional feature costs.

The code is optimized strictly for byte count. It ignores standard C style and relies on GCC-specific behavior.

## Reference

- **FEN** is the standard one-line notation for a chess position. Most chess programs and websites can export it.
- **Input is not validated.** The FEN engines accept any position, and Kanon+B plays any typed move that fits the geometry, even if it leaves the king in check. Kanon+E ignores illegal moves without a message.
- **UCI is not supported.** Chess programs with a graphical board need an adapter.
- **Memory:** Kanon+E reserves 128 MB for its position table and used about 1.5 MB of it in our test game. The other engines need almost none.
- **File size:** Do not reformat the files. A trailing newline already adds a byte. Check with `wc -c`.

## License

MIT, see [LICENSE](LICENSE).
