# Preprocess api doc

## Input

default : train/audio/{category}/*.wav, test/audio/.wav
option = .wav (single file)

## Output

[(filename, transformed_data, output)] ({preprocess}_train_np.javista)
[(filename, transformed_data)] ({preprocess}_test_np.javista)