This project presents a real-time hand gesture recognition system built using a Convolutional Neural Network (CNN), trained on the LeapGestRecog dataset. The goal is to enable computers to accurately interpret human hand gestures, unlocking intuitive touch-free interactions.

The dataset contains 10 gesture classes such as Palm, L, Fist, Thumb, OK, and more. Images were preprocessed by converting to grayscale, resizing to 64×64, normalizing pixel values, and augmenting them through rotation, shifts, zooming, and horizontal flipping to improve generalization.

The CNN architecture consists of three convolutional blocks (32→64→128 filters), Batch Normalization, MaxPooling layers, and Dense layers with Dropout for regularization. The model was trained for 40 epochs and achieved strong accuracy on unseen test images. A live OpenCV pipeline was added to capture hand gestures from a webcam, process the Region of Interest (ROI), and perform real-time prediction with the trained model.

This system demonstrates a practical and accessible use of deep learning for gesture-based controls. Such applications are valuable for AR/VR interfaces, accessibility tools, robotics control, and touchless interfaces in healthcare or public spaces. The project showcases how deep learning and multimodal interaction can create seamless human-computer communication.
