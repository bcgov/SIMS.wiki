# Goal

- Anticipate possible production issues due to a high application load in main areas as much as possible.
- Tests will initially be conducted on the DEV environment that has the same resources right now as production.

## Framework

- [K6](https://k6.io/docs/) will be used to execute the load tests to be created and be available in the GitHub repository.
- The test scenarios should be available to be executed at any point.

### Reason to choose K6

- It has an Open Souce version.
- Tests can be written in javascript. "JavaScript is not generally well suited for high performance. To achieve maximum performance, the tool itself is written in Go, embedding a JavaScript runtime allowing for easy test scripting." (source https://k6.io/docs/).
- Out-of-box output visualization can be extended (https://k6.io/blog/ways-to-visualize-k6-results).
- It seems to be a well-known and largely used framework.
- Extensive documentation and articles about it.
