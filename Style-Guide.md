## iOS Linting (Manual)
SwiftLint enforces Swift style and conventions and keeps the codebase consistent and maintainable. Please find and fix all linter errors before committing.:
```
./Pods/SwiftLint/swiftlint autocorrect
```

## Git Hook
If you wish, you can automate running SwiftLint with a pre-commit hook. Place this script in `.git/hooks/` (Credit: Ansh Godha)
```
#!/bin/sh
# This is still in testing.

# Set path for the SwiftLint script
SWIFT_LINT=./Pods/SwiftLint/swiftlint

# Ensure the swiftlint executable actually exists
if [[ -e "${SWIFT_LINT}" ]]; then
  echo "SwiftLint Start..."
else
  echo "SwiftLint does not exist, please download from https://github.com/realm/SwiftLint"
  exit 1
fi

# Run the autocorrect script
$SWIFT_LINT autocorrect

# Re-add everything
git add .
```

## Reference
- [DTI Code Quality Guide](https://dev.cornelldti.org/docs/guide-code-quality/#swiftlint)
- [SwiftLint](https://github.com/realm/SwiftLint)