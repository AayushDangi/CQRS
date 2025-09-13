# CQRS
Command Query Responsibility Segregation

Command Query Responsibility Segregation, is an architectural pattern that separates the concerns of handling commands (write operations) from handling queries (read operations) within a system, particularly beneficial in microservices architectures. In this setup, Kafka acts as an event bus, ensuring that changes to the write model are communicated asynchronously and reliably to the read models.
