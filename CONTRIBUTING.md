# Contributing to JVMines

Thank you for your interest in contributing to JVMines! This project is maintained as a historical archive and preservation of Java applet development from the late 1990s.

## About This Project

JVMines is a nostalgic recreation of the Minesweeper game in Java, originally developed in 1997. The project is published on GitHub for archival, educational, and community preservation purposes. **All code remains in its original 1997 form** — contributions should respect this historical nature.

## How to Contribute

### Reporting Issues

If you find any bugs or issues:
1. Describe the problem clearly
2. Include steps to reproduce the issue
3. Note your Java version and environment

### Code Improvements

Contributions are welcome! Areas where improvements would be appreciated:

- **Modernization**: Update the code to work with modern Java versions
- **Documentation**: Improve code comments and documentation
- **Bug Fixes**: Fix any identified bugs or issues
- **Code Quality**: Refactoring for better readability and maintainability
- **New Features**: Enhancements to gameplay or UI

### Guidelines for Code Changes

1. **Java Standards**: Follow standard Java naming conventions and style
2. **Comments**: Maintain code comments explaining complex logic
3. **Compatibility**: Ensure changes work with Java 1.1+ features (or document Java version requirements)
4. **Testing**: Test your changes thoroughly
5. **Documentation**: Update README.md and comments if behavior changes

### Submitting Changes

1. Fork or clone the repository
2. Make your changes in a separate branch or directory
3. Test thoroughly
4. Document your changes with clear commit messages
5. Submit your changes for review

## Development Setup

### Compilation
```bash
javac *.java
```

### Running the Game
```bash
appletviewer java.html
```

## Code Structure Reference

- **jvmines.java**: Main applet class
- **mines.java**: Game engine and logic
- **cell.java**: Individual cell/button component
- **custombutton.java**: Reusable button component
- **digitaldisplay.java**: Score/timer display component

## Questions or Suggestions?

Feel free to document your ideas and improvements. This is a learning and preservation project focused on maintaining a working snapshot of 1990s Java applet development. All contributions that enhance documentation, fix critical issues, or add clarity are valued.

## Acknowledgments

- Original concept: Microsoft Minesweeper
- Original implementation: umbio (1997)
- Contributors: [Add your name here when contributing]

Thank you for helping preserve this piece of Java history!
