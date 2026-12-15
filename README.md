# Glyph and expression modelling

The handwriting came as pen strokes. I turned them into images for the CNN, then worked with whole expressions using an RNN for infix notation and a transformer for postfix notation.

The [transformer notebook](notebooks/03_part3_transformer_postfix.ipynb) records a rise in validation Levenshtein accuracy from about 0.48 to 0.79 when the model used its own previous predictions. The RNN run stopped early, so its results still need checking.

## Notebook guide

- [01_part1_cnn_glyph](notebooks/01_part1_cnn_glyph.ipynb)
- [02_part2_rnn_infix copy](notebooks/02_part2_rnn_infix%20copy.ipynb)
- [03_part3_transformer_postfix](notebooks/03_part3_transformer_postfix.ipynb)
- [eval_part1](notebooks/eval_part1.ipynb)
- [eval_part3](notebooks/eval_part3.ipynb)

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
