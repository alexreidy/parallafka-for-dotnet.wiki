## Roadmap
* [x] Confluent Kafka adapter
  * [x] Reorganize project structure and add a subproject for the Confluent Kafka adapter.
  * [x] Implement and write tests.
* [ ] Tests including integration tests against real Kafka. Hopefully we can use the same test code and sub in real Kafka instead of mock.
* [ ] Implement and test PauseConsumptionWhenUncommittedRecordCountExceeds.
* [ ] Error handling, logging.
* [ ] Documentation.
* [ ] Refactor / cleanup.
* [ ] Optimize.
* [ ] Throughput optimizer mode: adaptive thread count