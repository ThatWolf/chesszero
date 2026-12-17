# ChessZero plan

A chess bot in the style of Leela Chess Zero and AlphaZero. A neural network
gives a policy (which moves look good) and a value (who is winning) for each
position. A tree search uses those outputs to pick moves. The bot trains from
games it plays against itself.

Status: plan only. No code yet.

## Language

- Start with Python only. It is fast to write and has good chess and
  machine-learning libraries. A small bot trains and plays on CPU with it.
- Keep the search step separate. Tree search is the slow part. Move only that
  step to C++ or Rust later, if the bot is too slow. The data format and the
  network stay the same, so this change can wait.
- Do not start with C++. Leela Chess Zero uses C++ for speed, but that adds
  much work before you see any learning.

## Libraries

- **python-chess** for chess rules, legal moves, and game results. It also has
  a helper for UCI later. UCI is the standard way chess programs talk to
  chess apps.
- **PyTorch** for the policy and value network and for training.
- **numpy** for board encoding and data storage.
- **pytest** for tests.
- **Later, if needed:** TensorBoard or plain CSV files for training logs. ONNX
  for exporting the network to other tools. The Python standard library
  `multiprocessing` module for parallel self-play.

All of these install and import in the current Linux workspace.

## Repository layout

```
README.md
.gitignore
pyproject.toml
docs/
  plan.md              # this plan
src/chesszero/
  encoding.py          # board -> number grid, move -> index
  model.py             # policy and value network, save/load
  search.py            # tree search (Monte Carlo tree search)
  selfplay.py          # bot plays itself, writes game data
  train.py             # train the network on game data
  arena.py             # pit two networks against each other
  uci.py               # chess app interface (later)
  __main__.py          # command-line entry: selfplay, train, arena, play
tests/
  test_encoding.py
  test_search.py
  test_pipeline.py
data/                  # game data (ignored by git)
checkpoints/           # saved networks (ignored by git)
```

One module for each job. Data and saved networks stay out of git because they
grow large.

## Key choices to settle first

1. **Board encoding:** 8 recent positions, 12 piece planes each, plus castling
   rights and side to move. This is simple and close to Leela's idea.
2. **Move encoding:** one index per from-square, to-square, and promotion type.
   It is easy to check and test.
3. **Value rule:** every value is from the point of view of the player to move.
   This rule must be the same in training and search, or the bot learns wrong.
4. **Measurement first:** a fixed set of test positions and a small arena.
   Without them, you cannot tell if a change makes the bot better.

## Milestones, ranked by value

1. **A full learning loop that works, even if weak.** Self-play games go to a
   data folder. Training reads that data. A new network plays the old network.
   This loop is the whole project in small form. If it runs, everything else
   is tuning.
2. **A way to measure progress.** An arena that pits two networks over N games
   with both colors, a win-rate gate (accept a new network only if it wins
   enough), and tests for rules, encoding, and mate-in-one search. Speed and
   strength gains are worthless if you cannot see them.
3. **Correct search.** Tree search with visit counts, a small amount of random
   noise at the root for variety, and a temperature setting. Temperature means
   how much the bot picks weaker moves on purpose: high at the start of a
   game, zero later.
4. **Speed.** Measure positions per second first. Then batch evaluations where
   the network scores many positions at once, run self-play games in parallel,
   and only then consider moving search to C++ or Rust.
5. **Scale.** Bigger network, more search steps, more games, a larger replay
   buffer (the stored old games), and resume training from a checkpoint. Leela
   Zero got strong by running this loop for a long time on fast hardware, not
   from one clever trick.
6. **Play it.** A simple terminal play mode, then a UCI mode for chess apps.
   This comes last because it is a small gain next to strength.

Short version: first make the loop run, then make it visible, then make it
correct, fast, and big.
