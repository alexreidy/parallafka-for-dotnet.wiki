## Roadmap
* [ ] Confluent Kafka adapter
  * [ ] Reorganize project structure and add a subproject for the Confluent Kafka adapter.
  * [ ] Implement and write tests.
* [ ] Implement and test PauseConsumptionWhenUncommittedRecordCountExceeds.
* [ ] Integration tests against real Kafka. Hopefully we can use the same test code and sub in real Kafka instead of mock.
* [ ] Error handling.
* [ ] Documentation.
* [ ] Refactor / cleanup.
* [ ] Optimize.
* [ ] Throughput optimizer mode: adaptive thread count