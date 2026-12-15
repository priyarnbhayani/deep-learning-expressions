# Glyph and expression modelling

I converted pen strokes into images so a CNN could recognise individual handwritten symbols. For whole expressions, I used an RNN to read infix notation such as `2 + 3` and a transformer to read postfix notation such as `2 3 +`.

The [transformer notebook](notebooks/03_part3_transformer_postfix.ipynb) records a rise in validation Levenshtein accuracy from about 0.48 to 0.79 when the model used its own previous predictions. The RNN run stopped early, so its results still need checking.

## Notebook guide

- [1. Recognising handwritten symbols with a CNN](notebooks/01_part1_cnn_glyph.ipynb)
- [2. Reading infix expressions with an RNN](notebooks/02_part2_rnn_infix%20copy.ipynb)
- [3. Reading postfix expressions with a transformer](notebooks/03_part3_transformer_postfix.ipynb)
- [Evaluating individual symbols](notebooks/eval_part1.ipynb)
- [Evaluating postfix expressions](notebooks/eval_part3.ipynb)

## Running the notebooks

Match the glyph, infix and postfix tasks to `glyph_80k.h5`, `infix_88k.h5` and `postfix_208k.h5`. Each training notebook produces a separate checkpoint. The evaluation notebooks cover parts 1 and 3. Report glyph accuracy separately from complete expression accuracy. One incorrect symbol can invalidate an otherwise correct sequence.

The example checks `count_params` without loading any handwriting samples. Set the HDF5 paths before training.

```sh
# In a separate Python environment
python -m pip install jupyterlab -r requirements.txt
python check_example.py
jupyter lab
```

The training notes remain in the notebooks. Saved outputs and execution counts have been cleared. Check the installation cells against your hardware.
