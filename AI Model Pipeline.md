# AI Model Pipeline

Briefly:

1. Use OpenCV for cropping the video frame to only include the hand, as to decrease the amount of data being transferred to the next actor.
2. In the current AI Model, it seems that MediaPipe is not being used for any training or inference (inference means that it's trying to make a guess as to whatever it sees). However, in a proposal for the new AI Model, we want to use MediaPipe to transform the image data to a bunch of 3d coordinates that are the landmarks that MediaPipe extracts.
3. In the current PyTorch model, we believe it's trained on only the image data, so it results in a very huge model size of 8mb, which cannot fit much hardware. However, if we use the proposed AI model, we can train it on 3d coordinates instead of raw image data, which will give us a few technical advantages, including a smaller AI model size that could potentially fit on the hardware we have.

See the diagram below:
![AI Model Pipeline Explanation Diagram](./assets/AI%20Model%20Pipeline%20Explanation%20Diagram_compressed_page-0001.jpg)

Notes:

- Original: https://discord.com/channels/1030213789641084928/1568364347003240479/1573755359657467944
