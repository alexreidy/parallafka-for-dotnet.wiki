## Roadmap
* [ ] Confluent Kafka adapter
  * [ ] Reorganize project structure and add a subproject for the Confluent Kafka adapter.
  * [ ] Implement and write tests.
* [ ] Integration tests against real Kafka. Hopefully we can use the same test code and sub in real Kafka instead of mock.
* [ ] Implement and test PauseConsumptionWhenUncommittedRecordCountExceeds.
* [ ] Error handling, logging.
* [ ] Documentation.
* [ ] Refactor / cleanup.
* [ ] Optimize.
* [ ] Throughput optimizer mode: adaptive thread count