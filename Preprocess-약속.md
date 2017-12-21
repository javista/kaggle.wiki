# Preprocess api doc

## Input

default : train/audio/{category}/*.wav, test/audio/.wav <br>
option = .wav (single file) <br>
* audio file의 경우 16000Hz로 1초, 즉 161 column matrix인 것. <br>

## Output

[(filename, transformed_data, output)] ({preprocess}_train_np.javista) <br>
[(filename, transformed_data)] ({preprocess}_test_np.javista)