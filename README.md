# Flutter Freehand Shape Detector Preview

A technical showcase for a reusable Flutter/Dart component that classifies hand-drawn strokes into geometric shape candidates.

The commercial source kit includes the reusable implementation, example app, tests, integration documentation, and a non-exclusive commercial license.

[Get the Flutter Freehand Shape Detector source kit on Gumroad](https://modulardevtools.gumroad.com/l/flutter-freehand-shape-detector)

## What it provides

The component accepts sampled points from a user-drawn stroke and returns:

- Detected shape type
- Confidence score
- Optional geometric data
- Nullable results for unsupported or low-confidence strokes

The detector is designed to be integrated into an existing Flutter application that already owns gesture capture, rendering, persistence, and application behavior.

## Processing flow

```text
User gesture
    |
    v
Sampled stroke points
    |
    v
ShapeDetector.detect(...)
    |
    v
DetectedShape
    |
    +--> Shape type
    +--> Confidence score
    +--> Optional geometry
```

The host application can then decide whether to display the result, replace the stroke with a geometric shape, save it, or ask the user to draw again.

## Integration boundary

The host application supplies:

- Gesture capture
- Local coordinate mapping
- Stroke rendering
- Shape replacement
- Undo and redo
- Persistence
- Export
- Product-specific interaction rules

The detector focuses on classifying the sampled stroke.

## Core API concept

The integration pattern is intentionally small:

```dart
final result = ShapeDetector().detect(points);

print(result.type);
print(result.confidence);
print(result.geometry);
```

Each point contains a local position and an elapsed-time value.

```dart
StrokePoint(
  position: localPosition,
  t: elapsedSeconds,
)
```

The host should collect points during a single continuous gesture and call the detector when the stroke ends.

## Candidate shape families

Depending on the stroke and sampling quality, the detector can classify candidates such as:

- Lines
- Circles and ovals
- Semicircles
- Triangles
- Quadrilaterals
- Polygons
- Five-point stars

The classifier is heuristic. Results depend on stroke quality, input device, sampling density, scale, and how closely the user draws the intended shape.

## Illustrative result

The following demonstrates the type of result a host application can consume:

```text
Input: one sampled freehand stroke
Detected type: triangle
Confidence: 0.84
Geometry: optional bounds and vertices
```

The example output is intentionally summarized. The host application decides how to visualize or use the geometry.

## Example application

The commercial kit includes a small Flutter demonstration app with:

- A drawable surface
- Finger, stylus, and mouse gesture input
- Detected shape text
- Confidence display
- Clear control
- Local browser execution support

The demonstration displays the raw stroke and reports the classification result. It provides an integration reference for a larger host application.

## Verification workflow

The source kit includes core tests and an example widget test. The documented verification workflow is:

```bash
flutter pub get
flutter analyze
flutter test

cd example
flutter pub get
flutter analyze
flutter test
flutter run -d chrome
```

The tests cover invalid short strokes, ideal line detection, and rejection of tiny marks. Broad real-device accuracy across every supported shape requires testing in the buyer's own application and input environments.

## Limitations

The component is provided as a reusable source integration kit.

The host application remains responsible for:

- Capturing gesture input
- Rendering strokes and replacement shapes
- Deciding when a result is accepted
- Handling low-confidence results
- Supporting undo and redo
- Saving and exporting drawings
- Testing device-specific behavior

Recognition is heuristic and may return `none` or misclassify irregular strokes. The preview documentation does not claim broad production accuracy across all devices, platforms, shapes, or drawing styles.

## Repository scope

This public repository contains technical documentation and a sanitized showcase.

The paid source implementation, full package files, example project, tests, and license are distributed separately through Gumroad.

[Purchase the Flutter Freehand Shape Detector source kit](https://modulardevtools.gumroad.com/l/flutter-freehand-shape-detector)

## License

This preview repository contains documentation for demonstration purposes.

The commercial source kit is distributed under the license included with the purchased package. Review that license before integrating the source into a project.

## Related links

- [Flutter Freehand Shape Detector on Gumroad](https://modulardevtools.gumroad.com/l/flutter-freehand-shape-detector)
- [Modular Dev Tools on Gumroad](https://modulardevtools.gumroad.com/)
