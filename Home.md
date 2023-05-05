# Welcome to the Boomerang wiki!

### Development Notes
* [Commit #7e7da69801c13a21e0c72780b76d115fd033a64e](https://github.com/johneastman/boomerang/commit/7e7da69801c13a21e0c72780b76d115fd033a64e): Due to how I implemented the Pratt Parser, the methods for each operator type (prefix, infix, postfix, etc.) referred to the same method. Thus, I removed those dictionaries and called the methods directly in `self.expression`. However, I want to save that commit in case I need to refer back to it in the future.
* Flash templates documentation: https://jinja.palletsprojects.com/en/3.1.x/templates/
