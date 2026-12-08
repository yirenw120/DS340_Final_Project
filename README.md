# BoulderSense

DS340 Final Project, Fall 2026  
Zihan Yan and Yiren Wang

## About the Project

We tried to predict Kilter Board climbing grades using the holds in a route and the wall angle. We trained a Random Forest, CNN, BiGRU, and GNN, and compared their results. We also tried combining their predictions in an ensemble and looked at where the models made larger errors.

We made a small interactive demo in Colab. You can choose a route, change the wall angle, or remove a middle hold to see how the predicted grade changes.

## Data and Saved Models

We used the public Kilter Board dataset:  
https://huggingface.co/datasets/Vilin97/KilterBoard

We filtered out routes with fewer than five ascents and records with missing or unusable information. After filtering, we had 43,871 training records, 5,303 validation records, and 5,398 test records. Routes were split by UUID so the same route would not appear in multiple sets.

Our processed data, trained model checkpoints, and saved prediction files are available in the following Google Drive folder:

**Google Drive:** https://drive.google.com/drive/folders/18l3h6CmG34DENALjOdVB2UYEjAtFk0cy?usp=drive_link

These files are provided to help reproduce our experiments and run the interactive demo without retraining all the models from scratch.

## Notebooks

- `data processing.ipynb` — cleans the data and prepares the features and hold sequences.
- `random forest.ipynb` — Random Forest models.
- `CNN.ipynb` — CNN model.
- `sequence.ipynb` — greedy hold ordering and BiGRU model.
- `GNN.ipynb` — graph model and model comparison.
- `Ensemble_Uncertainty_Analysis.ipynb` — ensemble weights, prediction intervals, and error analysis.
- `BoulderSense_Demo.ipynb` — interactive demo.

## Running the Code

We used Google Colab and Google Drive. The notebooks expect the files to be in `MyDrive/340 Project/`.

Download the files from the Google Drive link above and place them in your own Google Drive, keeping the original folder structure. If you use a different folder, update the file paths in the notebooks accordingly.

### Running the Demo

1. Open `BoulderSense_Demo.ipynb` in Google Colab.
2. Mount Google Drive.
3. Run the cells in order.

The demo uses the saved models and processed data files, so no additional model training is required.

### Reproducing the Experiments

To run the project from the beginning, start with `data processing.ipynb`, then run the Random Forest, CNN, sequence, and GNN notebooks. Finally, run `Ensemble_Uncertainty_Analysis.ipynb`, which uses the saved model prediction files.

A GPU is recommended for training the neural networks.

## Dependencies

- pandas
- NumPy
- scikit-learn
- PyTorch
- matplotlib
- SciPy
- ipywidgets

## Notes

The demo predictions for changed angles or removed holds are just model estimates, not verified climbing grades. More details, experimental results, and limitations are discussed in our final paper.
