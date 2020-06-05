## Design

* The lib core uses smart constructors heavily to represent the domain, and separate how this is represented internally from its final presentation.
* Notes as well as interesting examples about smart constructor implementations in Scala can be found here https://gist.github.com/tpolecat/a5cb0dc9adeacc93f846835ed21c92d2, and heated debate on the topic here https://twitter.com/drwjharvey/status/1072090509504581638
* All of the lib core parsing errors have fail-fast semantics, meaning that errors are not accumulated, https://typelevel.org/cats/datatypes/validated.html is a data structure that could be used instead of the `Either` data type, to implemente fail-slow parsing semantics that on failure include a more detailed error report.
* On effect systems, there are only two instructions that interact with the outside world, and for simplicity sake an affect system was not used to model this, if required, this could be added.