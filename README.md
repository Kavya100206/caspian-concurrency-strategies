# Caspian SDK Concurrency Strategies

> **Note**: This repository contains an independent implementation of concurrency strategies for overlapping messages in the Caspian SDK, originally developed as an upstream contribution. It serves as a technical portfolio project to showcase the engineering work, architectural design, and rigorous testing involved in solving complex concurrency problems for event-driven systems.

## What this project is
This project provides an advanced concurrency management system for event-driven bots and agents built with the Caspian SDK. It introduces explicit strategies for handling overlapping messages (messages arriving in the same conversation while a previous message is still being processed). 

The implementation spans both the **Python** and **TypeScript** SDKs, providing a unified architectural approach across language boundaries.

## Problem Being Solved
When building AI agents or chat bots, handling inbound events sequentially is straightforward, but users often send "bursts" of messages—multiple messages in quick succession. Without explicit concurrency controls:
1. Handlers might run simultaneously, causing race conditions in conversation state or downstream LLM context windows.
2. The agent might attempt to reply to the first message without seeing the subsequent clarifications from the user.
3. System resources can be exhausted by rapidly spawning overlapping jobs.

## Why Overlapping Messages Require Explicit Concurrency Semantics
A robust messaging SDK cannot assume that a single default behavior fits all use cases:
- An LLM-based agent might prefer to wait and accumulate context (queue or debounce).
- A fast stateless action bot might prefer to process everything instantly (parallel).
- A rate-limited system might prefer to shed load during bursts (drop).

Providing explicit concurrency semantics at the SDK level delegates the complexity of state tracking, timers, and threading away from the application developer and into the runtime, ensuring thread-safe, predictable behavior.

## Concurrency Strategies
This implementation introduces four concurrency strategies that can be configured via the `on_overlap` (Python) or `onOverlap` (TypeScript) parameter:

1. **`queue` (Default)**: Messages are strictly serialized. If a message is being processed, subsequent messages are enqueued and processed FIFO once the current handler finishes. Ensures order and prevents race conditions without dropping data.
2. **`drop`**: Only the first message is processed. If a handler is currently in flight for a conversation, any new messages arriving in that conversation are immediately discarded. Useful for load shedding.
3. **`debounce`**: Waits for a specified period (`debounce_ms`) of silence before processing. If a new message arrives before the timer expires, the timer resets and the previous message is rolled into the queue behind the latest message. Ideal for LLMs that should wait for the user to finish typing a multi-message thought.
4. **`parallel`**: No serialization is enforced. Handlers are invoked immediately for every incoming message. Useful for independent stateless commands.

## Architecture & Design Overview
The design relies on per-conversation state machines:
- **Conversation Partitioning**: Concurrency state is partitioned strictly by `conversation_id`. A long-running handler in Conversation A does not block messages arriving in Conversation B.
- **In-flight Tracking**: A synchronized counter tracks active handlers per conversation.
- **Worker Queues**: Background workers or asynchronous tasks drain the queues to prevent blocking the main event-polling loop.
- **Race Condition Prevention**: Locks (Python) and strict event-loop semantics (Node.js) are used to ensure that reading the state and incrementing the in-flight counter happen atomically, preventing phantom concurrency leaks.

## Python Implementation
The Python implementation uses `threading.Lock` and synchronous background threads:
- A `_conv_states` dictionary maps conversation IDs to a `ConversationState` object containing a `pending` list, an `in_flight_count`, and a local `lock`.
- `dispatch_pending()` evaluates the strategy and decides whether to spawn a worker thread, discard the message, or append to the queue.
- Timers for `debounce` are handled using `threading.Timer`, with strict cancellation flows if the SDK client is closed to prevent dangling threads.

## TypeScript Implementation
The TypeScript implementation uses Promises and `setTimeout`:
- Uses a `Map` of `ConversationState` tracking `inFlightCount`, `pending` queues, and a `debounceTimer`.
- Relies on JavaScript's single-threaded event loop to guarantee atomic state updates across the synchronous portions of the message dispatcher.
- Employs an asynchronous `queueWorker` loop to await handler resolution before pulling the next message from the queue, maintaining FIFO ordering.

## Testing Strategy
The test suite enforces rigorous concurrency correctness. It doesn't just check if messages were processed, but *proves* how they were processed.

Important test cases:
- **Queue Strict Serialization**: Asserts that the peak `max_in_flight` counter never exceeds 1 per conversation, even with artificial handler delays.
- **Race-Condition Stress Test**: Simulates dozens of conversations receiving overlapping bursts simultaneously to ensure the state machine and lock acquisitions do not leak concurrency.
- **Exception Resilience**: Proves that a handler raising an exception does not stall the worker queue for subsequent messages in that conversation.
- **Debounce Timer Race**: Ensures that firing debounce timers correctly re-evaluate the `in_flight_count` before jumping the queue.

## Example Usage

### Python
```python
from caspian_sdk import CommClient

client = CommClient()

@client.on_message
def handler(message):
    print(f"Processing {message.text}")

# Polls for messages, strictly serializing per conversation
client.listen(on_overlap="queue") 

# Or use debounce to wait for users to finish typing
# client.listen(on_overlap="debounce", debounce_ms=500)
```

### TypeScript
```typescript
import { CommClient } from "caspian-sdk";

const client = new CommClient();

client.onMessage(async (message) => {
  console.log(`Processing ${message.text}`);
});

// Polls for messages, ignoring new ones if we are busy
client.listen({ onOverlap: "drop" });
```

## Limitations / Current Status
- **Instance-local State**: The concurrency tracking is in-memory within a single SDK process. If multiple SDK instances are run concurrently via load balancing, per-conversation serialization guarantees would require a distributed lock (e.g., Redis), which is out of scope for the current design.
- **Memory Growth**: While conversation state is deleted when queues drain, extremely large queues or permanent stall bugs in custom handlers could lead to memory accumulation.
