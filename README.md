# Code and data to fine-tune ROBE experts and a general model for event classification

## usage

We fine-tune all models on Snellius: run _train_single_model.sh_ to fine-tune a model. Parameters should be adjusted in this file as well as in _finetune_with_click.py_ to change the label set (depending on the expert) and possibly hyperparameters like the amount of epochs (default = 20) 

## evaluation

We have a separate repository dedicated to evaluating the models: https://github.com/globalise-huygens/nlp-event-classifier-evaluation/tree/main


## publication

This code is used in the paper "ROBE: Reversed-Order-Biased-Experts for Extracting Extreme Long-tail Events from Historical Texts" by Stella Verkijk and Piek Vossen (2026), available here: https://ceur-ws.org/Vol-4340/paper21.pdf
