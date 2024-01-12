**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

The **Net.Leksi.LibRubik2** library allows you to calculate the state of a 2x2x2 Rubik's cube under various movements. It also allows you to generate instructions to restore it to its assembled state. Can be useful in applications for training, for visualization, for returning the cube to its solved state.

All classes are contained in the `Net.Leksi.Rubik2` namespace.

* [Calculator](Calculator-en) - the main class that provides methods.
* [Color](Color-en) - set of edge colors.
* [Completeness](Completeness-en) - a set of statuses for the current coloring.
* [Face](Face-en) - a set of faces and projections.
* [Move](Move-en) - an object that describes one movement performed by a face or projection.
* [Spin](Spin-en) - a set of movements performed by edges and projections.
* [State](State-en) - an object that describes the state (coloring) of the cube.

It is also suggested that you familiarize yourself with the demo project:
- [Demo:Rubik2Console](Demo-Rubik2Console) - a console application that uses the capabilities of the library.

Sources are [here](../tree/master)

NuGet Package: [Net.Leksi.LibRubik2](https://www.nuget.org/packages/Net.Leksi.LibRubik2/)

**Next:** ([Calculator](Calculator-en))