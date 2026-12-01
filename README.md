Image Generation with GANs

Hello there! 🙋🏻‍♀️

This project explores generating realistic-looking airplane images with a Generative Adversarial Network (GAN). A custom generator and discriminator are trained together: the generator learns to create images, while the discriminator learns to distinguish generated images from real ones. Through this competition, the generator learns a latent space that approximates patterns in the distribution of the training images.

## Project overview

- **Goal:** Generate new airplane images that resemble examples from the real image dataset.
- **Approach:** Train a custom GAN with a generator and discriminator.
- **Training data:** A small sample of real airplane images, included in the project folder for use with the project.
- **Training budget:** Fewer than 200 epochs, due to limited compute resources.

The limited dataset size and training time make this an experimental project. Generated images may show recognizable airplane features while still containing visual artifacts or inconsistencies.

## How GAN training works

The generator takes a latent vector (a compact representation of random input) and attempts to turn it into an airplane image. The discriminator receives both real training images and generated images and predicts whether each image is real or generated. Training updates both networks so the generator gradually produces samples that better resemble the training data.

## Dataset

The project uses real airplane images provided in its dataset folder. The model was trained on a limited sample because of resource constraints. Dataset size, image dimensions, and preprocessing details depend on the files and configuration included with the project.

## Training

Training was limited to fewer than 200 epochs. This reflects the available compute budget and is not necessarily enough for the model to converge. Results can vary with the dataset sample, model architecture, hyperparameters, and training duration.

## Results and limitations

This project is a learning experiment in generative modeling. It does not guarantee photorealistic output. A small training sample and short training run can limit image variety and quality, and GAN training can be unstable.
