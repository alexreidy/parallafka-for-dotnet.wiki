## Roadmap
* [x] Confluent Kafka adapter
  * [x] Reorganize project structure and add a subproject for the Confluent Kafka adapter.
  * [x] Implement and write tests.
* [ ] Tests including integration tests against real Kafka. Hopefully we can use the same test code and sub in real Kafka instead of mock.
  * [x] Base test class with abstract consumer and producer providers for dealing with a topic.
  * [x] Tests for same-key order guarantee and basic "assert it consumes everything."
  * [ ] Tests for code contracts: e.g. consumer poll cancellation token and EOF.
  * [ ] Tests for PauseConsumptionWhenUncommittedRecordCountExceeds.
  * [ ] Tests for error handling / recovery. Verify all messages still get through.
* [ ] Implement and test PauseConsumptionWhenUncommittedRecordCountExceeds. Or should this be configurable (e.g. just a callback and control methods on IParallafka)?
* [ ] Error handling, logging.
* [ ] Documentation.
* [ ] Publish to NuGet.org
* [ ] Refactor / cleanup.
* [ ] Optimize.
* [ ] Throughput optimizer mode: adaptive thread count