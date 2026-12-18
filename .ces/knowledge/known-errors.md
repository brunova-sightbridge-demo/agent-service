# Known errors

## Checkout review (2026-12-18)

API health alone does not establish model, database, worker or source-index readiness. Verify OAuth callback/origin and document access when a chat or console login fails.

Use the cited tests and current source contract to reproduce a reported failure. Record the observed symptom, exact boundary, confirmed cause, correction and target verification when a new incident is established.

## Source evidence

- [README.md](../../README.md)
- [AGENTS.md](../../AGENTS.md)
- [Makefile](../../Makefile)
- [docker-compose.yml](../../docker-compose.yml)
- [agent-service/tests/test_chat_history_evaluation.py](../../agent-service/tests/test_chat_history_evaluation.py)
- [agent-service/tests/test_citation_behavior.py](../../agent-service/tests/test_citation_behavior.py)
- [agent-service/tests/test_continuity.py](../../agent-service/tests/test_continuity.py)
- [agent-service/tests/test_conversation_identity.py](../../agent-service/tests/test_conversation_identity.py)
- [agent-service/tests/test_conversational_reply.py](../../agent-service/tests/test_conversational_reply.py)
- [agent-service/tests/test_deployment_policy_and_passages.py](../../agent-service/tests/test_deployment_policy_and_passages.py)
