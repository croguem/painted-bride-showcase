# Art puzzle with AI image processing

An iOS puzzle that pairs artwork with visual clues. The native shell hosts the web puzzle, whose files cover puzzle interaction, weekly content, clue guides, and progress across rounds.

## Repository layout

The files below map to components in the private project. Each file is a reference placeholder. Build configuration, code, and data are kept private.

### Native app

- [`ArtPuzzle/`](ArtPuzzle/) — [`AppDelegate.swift`](ArtPuzzle/AppDelegate.swift), [`PuzzleServices.swift`](ArtPuzzle/PuzzleServices.swift), [`SplashView.swift`](ArtPuzzle/SplashView.swift), [`Info.plist`](ArtPuzzle/Info.plist), [`ArtPuzzle.entitlements`](ArtPuzzle/ArtPuzzle.entitlements)
- [`ArtPuzzle.xcodeproj/`](ArtPuzzle.xcodeproj/) — [`project.pbxproj`](ArtPuzzle.xcodeproj/project.pbxproj)
- Repository root — [`ArtPuzzle.storekit`](ArtPuzzle.storekit)

### Puzzle and artwork

- [`ArtPuzzle/web/`](ArtPuzzle/web/) — [`index.html`](ArtPuzzle/web/index.html), [`guides-v6.js`](ArtPuzzle/web/guides-v6.js), [`paintfeel.js`](ArtPuzzle/web/paintfeel.js), [`progression.js`](ArtPuzzle/web/progression.js), [`puzzle.js`](ArtPuzzle/web/puzzle.js), [`stories.js`](ArtPuzzle/web/stories.js), [`week-data.js`](ArtPuzzle/web/week-data.js), [`week.js`](ArtPuzzle/web/week.js)
- [`ArtPuzzle/web/art/cues/`](ArtPuzzle/web/art/cues/) — [`cues.json`](ArtPuzzle/web/art/cues/cues.json)

### Tests and verification

- Repository root — [`FreeLoop.xctestplan`](FreeLoop.xctestplan), [`Services.xctestplan`](Services.xctestplan), [`Smoke.xctestplan`](Smoke.xctestplan), [`package.json`](package.json)
- [`FreeLoopUITests/`](FreeLoopUITests/) — [`FreeLoopGuessTests.swift`](FreeLoopUITests/FreeLoopGuessTests.swift)
- [`ArtPuzzleUITests/`](ArtPuzzleUITests/) — [`SmokeTests.swift`](ArtPuzzleUITests/SmokeTests.swift)
- [`tests/`](tests/) — [`PuzzleServicesTests.swift`](tests/PuzzleServicesTests.swift), [`behavior.cjs`](tests/behavior.cjs), [`browser.cjs`](tests/browser.cjs), [`layout-and-resume.cjs`](tests/layout-and-resume.cjs), [`progression.cjs`](tests/progression.cjs), [`run-web.cjs`](tests/run-web.cjs), [`scoring.cjs`](tests/scoring.cjs), [`guess-feedback.cjs`](tests/guess-feedback.cjs)
- [`docs/`](docs/) — [`VERIFICATION.md`](docs/VERIFICATION.md)
