
## About npy generation
1.Remove the comments from several lines in `model.py`, specifically lines 178 to 181, as needed.
![image](https://github.com/user-attachments/assets/37a0b92d-1c1f-4fb8-a490-119fbca2fea4)

2.Set the batch size to the size of the training dataset, such as 1284 for MOSI. This way, all data can be added in one batch. If there is a GPU out of memory, use the CPU instead by removing all the cuda() calls.

3.Run or debug the program; just execute it to the specified location (in `model.py`, specifically lines 178 to 181)。
