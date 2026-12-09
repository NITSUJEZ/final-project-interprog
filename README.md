# Car Rental System

A menu-driven C++ console application developed for an academic intermediate programming project. It simulates rental operations using object-oriented programming and the Strategy design pattern.

## Features

- Add, list, remove and update rental cars.
- Rent and return cars, with availability tracking.
- Calculate rental charges based on duration and a selectable discount strategy.
- Validate numeric input for rental details.

## Run locally

With a C++17 compiler, from the repository root:

```sh
g++ -std=c++17 CODE.cpp -o car-rental
./car-rental
```

Choose option 1 to add a car, option 3 to rent it and option 4 to return it. Option 9 exits.

## Project structure

- `CODE.cpp` — standalone implementation and entry point.
- `header/` and `src/` — additional modularization work; not required to run the standalone program.

This is a classroom prototype: data is stored in memory during execution. It is not a production rental or payment system.

## Team members

- Justin Laurel
- Cedrick Mendoza
