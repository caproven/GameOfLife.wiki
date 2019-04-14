## Updates

Version 0.7

Added
- Drawing system written from scratch. Previous implementation using JButtons was embarassing and I finally had some free time to mess around with new stuff. New implementation is significantly faster, but more benchmarking has to be done on better hardware than my laptop.
- Slider to change speed (tick rate)
- Resizability! Change size of grid along with cell size on the grid.

Fixed
- Put restrictions in place over active windows when pulling up the resize window. Can no longer exploit to open mutliple instances of the program.

Other / Issues
- Removed custom multithreading usage. Using a Java Swing Timer appeared much more appropriate.