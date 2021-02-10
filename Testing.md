## Testing

This page contains information on how to run tests, and where tests are located. For more information about the folder structure checkout the [folder structure page](https://github.com/IT2901-SINTEF01/backend/wiki/Folder-structure)

### How to run tests
Run the test suite with 

```bash
dotnet test
``` 

### Where to find tests

All tests are located in `/BackendTests/`.

### Testing framework

This project uses [NUnit](https://nunit.org/), a unit-testing framework for all .Net languages. NUnits own documentation is available on their [documentation page](https://docs.nunit.org/articles/nunit/intro.html).

### Coverage and purpose
* What does the backend testing cover?

* In short: What is our purpose of doing testing?

This projects sees to serve as a man-in-the middle between Open Data sources and end-users. It is therefore critical that data being processed and displayed are correct in value and type. Writing tests is on way of assuring that these properties are maintained at entry, during processing and at exit.