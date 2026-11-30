# Lab 06 notes

Name: Wiktor Augustyniak

## Class

Command used to execute the script:

Two report rows I checked against the rules:

Observed counts at a limit of 20:

My explanation of one loop, return, or repeated record decision:

Agreed stopping point, if setup or time prevented completion:

## At home

Predicted selected labels and sizes at an individual limit of 250 MB, before running: (H1, 250), (H3, 150), (H1, 100)

Observed saved rows, and any explanation of a mismatch: scene_id,size_mb
H1,250
H3,150
H1,100

Prediction and observed result at 100 MB:
Prediction: (H1, 100)
Result: scene_id,size_mb
H1,100

One suggestion I accepted or changed and the example that checked it, or my own check if I used no LLM:
My check was whether the code used < or <= to compare with max_size_mb, in order to know if files of size equal to the limit are still considered, which they should be.
