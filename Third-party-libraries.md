EACirc uses external library for JSON config parsing and PCG pseudo random generator.

## JSON

* For JSON parsing we are using [json library](https://nlohmann.github.io/json/index.html) from author [Niels Lohmann](http://nlohmann.me/). Library is provided under MIT license.

## PCG C++

* We are using pcg32 algorithm from library [PCG random number generation](http://www.pcg-random.org), C++ edition. Library is provided under Apache License version 2.0. More information can be found in [README file](https://github.com/crocs-muni/eacirc/blob/master/external/pcg-cpp-0.98/README.md).

## Google test

* EACirc-streams and core are verified using unit and integreation tests. We use [Google test library](https://github.com/google/googletest) for that.