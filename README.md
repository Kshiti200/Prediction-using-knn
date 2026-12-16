# Sketch recognition with k-nearest neighbours

How much can a drawing’s bounding box tell us about its subject? This JavaScript classifier uses only width and height to predict one of eight labels — bicycle, car, clock, fish, guitar, house, pencil or tree.

## How a prediction works

1. [Feature extraction](common/featureFunctions.js) measures the horizontal and vertical span of the sketch points.
2. [The extraction script](feature_extractor.js) splits the ordered samples in half. It computes min–max scaling on the training half and applies the same bounds to the test half.
3. [The distance helper](common/utils.js) sorts training points by Euclidean distance. [The classifier](common/classifiers/knn.js) counts votes from the 50 nearest examples and returns the winning label and its neighbours. Ties go to the closest example with a tied label.

## What the two features capture

On the bundled split of 444 training and 444 test examples, the classifier gets **159/444 correct (35.81%)** at k = 50. It identifies 38 of 56 clocks but only 4 of 55 houses. Different outlines can share nearly identical bounding boxes. One contributor ID appears in both splits, so this score does not isolate performance on unseen artists.

## Inspect the browser demo

From the repository root, start a local server with Python 3.

```sh
python -m http.server 8000
```

Open `http://localhost:8000/web/viewer.html` to inspect the predictions and accuracy. The [viewer](web/viewer.html) reads the bundled [training](common/js_objects/training.js) and [test](common/js_objects/testing.js) arrays. Its sketch pad uses the same feature functions to locate a drawing among its neighbours. The [creator](web/creator.html) is the drawing collection interface.

## Execution limits

The repository includes feature arrays but omits the raw drawings, generated thumbnails and decision-boundary PNG. Some areas of the viewer may appear blank. The root-level Node scripts use `../common/` imports and expect a separate `../data/` hierarchy. [The evaluator](run_evaluation.js) also reads JSON splits and uses the `canvas` dependency to render the boundary. Installing dependencies alone will not make the full generation and evaluation pipeline run from a fresh clone.
