# Diabin

A planned app for tracking glucose and insulin, with a model that predicts glucose levels between readings.

## Status: early prototype

This repository currently holds the Flutter starter app with a Firebase project configured. **None of the features below are implemented here yet**, and there is no trained model in this repository.

## Planned features

- Log glucose readings, insulin doses and food intake
- Recognise food from photos
- Predict glucose over the day and show it as a graph
- Adapt predictions to each user as they add readings
- Later: read glucose without a finger prick, using an IR sensor

The planned stack is Flutter for the app, Firestore for storage, and a PyTorch LSTM + CNN model for prediction.

## Run it

```
cd flutter_app
flutter pub get
flutter run
```

Checks: `flutter analyze` and `flutter test`.

## Disclaimer

This is a student project, not a medical device. Don't use it to make decisions about insulin or treatment.
