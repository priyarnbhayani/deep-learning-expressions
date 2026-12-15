# Glyph and expression modelling

Compare three learning tasks involving mathematical expressions. A CNN classifies glyphs, an RNN processes infix sequences and a transformer processes postfix sequences. The saved RNN run was interrupted and requires verification.

## Notebook guide

Open these files in Jupyter. Saved cell outputs and execution metadata have been cleared. Review data paths, model downloads and API calls before running.

- [01_part1_cnn_glyph](notebooks/01_part1_cnn_glyph.ipynb)
- [02_part2_rnn_infix copy](notebooks/02_part2_rnn_infix%20copy.ipynb)
- [03_part3_transformer_postfix](notebooks/03_part3_transformer_postfix.ipynb)
- [eval_part1](notebooks/eval_part1.ipynb)
- [eval_part3](notebooks/eval_part3.ipynb)

This source selection excludes the original data, credentials and model weights. Some experiments require additional local inputs.

## Running the notebooks

Match the glyph, infix and postfix tasks to `glyph_80k.h5`, `infix_88k.h5` and `postfix_208k.h5`. Each training notebook produces a separate checkpoint. The evaluation notebooks cover parts 1 and 3. Report glyph accuracy separately from complete expression accuracy. One incorrect symbol can invalidate an otherwise correct sequence.

Use a separate environment for this project. Install the main packages with `python -m pip install jupyterlab -r requirements.txt`. Run `python check_example.py` to check `count_params` on small inputs without loading a model or reading the study data. Open the notebooks with `jupyter lab`. Check any installation cells against your hardware before running them.
