# Preprocess api doc

## Input

default : train/audio/{category}/*.wav, test/audio/.wav <br>
option = .wav (single file) <br>

## Output

[(filename, transformed_data, output)] ({preprocess}_train_np.javista) <br>
[(filename, transformed_data)] ({preprocess}_test_np.javista)