🟨 GROUP 07 — ASYNC, TASKS & CONCURRENCY
│
├── 27. TASK PROGRAMMING
│   │
│   ├── 27.01 CONCURRENCY FOUNDATIONS
│   │   ├── Sequential Execution
│   │   ├── Concurrent Execution
│   │   ├── Parallel Execution
│   │   ├── Synchronous versus Asynchronous Execution
│   │   ├── Concurrency versus Parallelism
│   │   ├── CPU-Bound versus I/O-Bound Operations
│   │   ├── Blocking versus Nonblocking Operations
│   │   ├── Blocking versus Asynchronous Waiting
│   │   ├── Latency
│   │   ├── Throughput
│   │   ├── Responsiveness
│   │   ├── Scalability
│   │   ├── Work versus Waiting
│   │   ├── Cooperative versus Preemptive Execution
│   │   └── Why Asynchronous Operations Do Not Require Dedicated Threads
│   │
│   ├── 27.02 TASK AND TASK<T>
│   │   ├── Task
│   │   ├── Task<T>
│   │   ├── Tasks as Representations of Operations
│   │   ├── Operations with and without Results
│   │   ├── Task Lifecycle
│   │   ├── Task.Status
│   │   ├── TaskStatus
│   │   │   ├── Created
│   │   │   ├── WaitingForActivation
│   │   │   ├── WaitingToRun
│   │   │   ├── Running
│   │   │   ├── WaitingForChildrenToComplete
│   │   │   ├── RanToCompletion
│   │   │   ├── Canceled
│   │   │   └── Faulted
│   │   ├── IsCompleted
│   │   ├── IsCompletedSuccessfully
│   │   ├── IsCanceled
│   │   ├── IsFaulted
│   │   ├── Result
│   │   ├── Exception
│   │   ├── Successful Completion
│   │   ├── Faulted Completion
│   │   ├── Canceled Completion
│   │   ├── Observing Completion
│   │   ├── Retrieving Results
│   │   ├── Task Identity
│   │   └── Task versus Thread
│   │
│   ├── 27.03 CREATING AND SCHEDULING TASKS
│   │   ├── Task.Run
│   │   ├── Task.Run for CPU-Bound Work
│   │   ├── Naturally Asynchronous APIs
│   │   ├── Calling Async APIs Directly
│   │   ├── Task.Factory
│   │   ├── Task.Factory.StartNew
│   │   ├── TaskFactory
│   │   ├── TaskScheduler
│   │   ├── TaskScheduler.Default
│   │   ├── TaskScheduler.Current
│   │   ├── TaskCreationOptions
│   │   ├── LongRunning
│   │   ├── AttachedToParent
│   │   ├── DenyChildAttach
│   │   ├── HideScheduler
│   │   ├── PreferFairness
│   │   ├── RunContinuationsAsynchronously
│   │   ├── Child Tasks
│   │   ├── Attached versus Detached Child Tasks
│   │   ├── Scheduling Overhead
│   │   └── Avoiding Unnecessary Task Creation
│   │
│   ├── 27.04 COMPLETED, DELAYED & PRECOMPLETED TASKS
│   │   ├── Task.CompletedTask
│   │   ├── Task.FromResult
│   │   ├── Task.FromException
│   │   ├── Task.FromException<T>
│   │   ├── Task.FromCanceled
│   │   ├── Task.FromCanceled<T>
│   │   ├── Task.Delay
│   │   ├── Delays with CancellationToken
│   │   ├── TimeProvider-Aware Delays
│   │   ├── Task.Delay versus Thread.Sleep
│   │   └── Allocation and Caching Considerations
│   │
│   ├── 27.05 COORDINATING MULTIPLE TASKS
│   │   ├── Task.WhenAll
│   │   ├── Task.WhenAny
│   │   ├── Waiting for All Operations
│   │   ├── Waiting for First Completion
│   │   ├── Starting Operations before Awaiting
│   │   ├── Sequential Awaiting
│   │   ├── Concurrent Execution
│   │   ├── Input Order versus Completion Order
│   │   ├── Collecting Multiple Results
│   │   ├── Multiple Failures
│   │   ├── Cancellation with Multiple Tasks
│   │   ├── Observing the Task Returned by WhenAny
│   │   ├── Processing Tasks as They Complete
│   │   └── Managing Losing Operations after a Winner
│   │
│   ├── 27.06 CONTINUATIONS & TASK COMPOSITION
│   │   ├── Continuations through await
│   │   ├── Task.ContinueWith
│   │   ├── TaskContinuationOptions
│   │   ├── OnlyOnRanToCompletion
│   │   ├── OnlyOnFaulted
│   │   ├── OnlyOnCanceled
│   │   ├── ExecuteSynchronously
│   │   ├── Continuation Scheduler Selection
│   │   ├── Task<Task>
│   │   ├── Task<Task<T>>
│   │   ├── Nested Tasks
│   │   ├── Unwrap
│   │   ├── Composition with await
│   │   └── await versus Manual Continuation Chains
│   │
│   ├── 27.07 TASKCOMPLETIONSOURCE
│   │   ├── TaskCompletionSource
│   │   ├── TaskCompletionSource<T>
│   │   ├── Externally Completed Operations
│   │   ├── SetResult / TrySetResult
│   │   ├── SetException / TrySetException
│   │   ├── SetCanceled / TrySetCanceled
│   │   ├── Competing Completion Paths
│   │   ├── RunContinuationsAsynchronously
│   │   ├── Callback-to-Task Conversion
│   │   ├── Event-to-Task Conversion
│   │   ├── Cleanup and Unsubscription
│   │   └── Avoiding Double Completion
│   │
│   ├── 27.08 VALUETASK
│   │   ├── ValueTask
│   │   ├── ValueTask<T>
│   │   ├── Synchronous Completion
│   │   ├── Allocation Tradeoffs
│   │   ├── Consumption Rules
│   │   ├── Repeated-Await Risks
│   │   ├── AsTask
│   │   ├── Preserve
│   │   ├── IValueTaskSource
│   │   ├── IValueTaskSource<T>
│   │   ├── ManualResetValueTaskSourceCore<T>
│   │   └── Task as the Default API Choice
│   │
│   ├── 27.09 WAITING, TIMEOUTS & COMPLETION
│   │   ├── await
│   │   ├── Task.Wait
│   │   ├── Task.WaitAll
│   │   ├── Task.WaitAny
│   │   ├── Task.Result
│   │   ├── GetAwaiter().GetResult()
│   │   ├── Task.WaitAsync
│   │   ├── Timeout-Based Waiting
│   │   ├── Cancellation-Based Waiting
│   │   ├── Timing Out a Wait versus Canceling Work
│   │   ├── Synchronous Blocking Risks
│   │   └── Deadlock / Starvation Risks
│   │
│   └── 27.10 TASK OWNERSHIP & STRUCTURED LIFETIME
│       ├── Task Ownership
│       ├── Observing Failures
│       ├── Observing Cancellation
│       ├── Unobserved Task Exceptions
│       ├── Fire-and-Forget Risks
│       ├── Tracking Background Tasks
│       ├── Application Shutdown
│       ├── Waiting for Owned Work before Shutdown
│       ├── Resource Lifetime
│       └── Avoiding Orphaned Operations
│
├── 28. ASYNC / AWAIT
│   │
│   ├── 28.01 ASYNC LANGUAGE FUNDAMENTALS
│   │   ├── async Keyword
│   │   ├── await Operator
│   │   ├── async Methods
│   │   ├── async Lambdas
│   │   ├── async Anonymous Functions
│   │   ├── Awaitable Expressions
│   │   ├── Supported Async Return Types
│   │   │   ├── Task
│   │   │   ├── Task<T>
│   │   │   ├── ValueTask
│   │   │   ├── ValueTask<T>
│   │   │   ├── void
│   │   │   └── Custom Task-Like Types
│   │   ├── Execution before First Incomplete await
│   │   ├── Suspension
│   │   ├── Resumption
│   │   ├── Synchronously Completed Awaitables
│   │   └── async Does Not Mean New Thread
│   │
│   ├── 28.02 ASYNC EXECUTION MECHANICS
│   │   ├── Compiler-Generated State Machines
│   │   ├── IAsyncStateMachine
│   │   ├── MoveNext
│   │   ├── Async Method Builders
│   │   ├── Awaiters
│   │   ├── Awaitable Pattern
│   │   ├── GetAwaiter
│   │   ├── IsCompleted
│   │   ├── OnCompleted
│   │   ├── UnsafeOnCompleted
│   │   ├── GetResult
│   │   ├── Local State across Suspension
│   │   ├── Continuation Registration
│   │   ├── Result Propagation
│   │   ├── Exception Propagation
│   │   └── State-Machine / Allocation Costs
│   │
│   ├── 28.03 ASYNC API DESIGN
│   │   ├── Task-Based Asynchronous Pattern (TAP)
│   │   ├── Async Naming Conventions
│   │   ├── Async Method Signatures
│   │   ├── Returning Tasks Directly
│   │   ├── Awaiting Internally
│   │   ├── Resource Lifetime across await
│   │   ├── Async All the Way
│   │   ├── async void
│   │   ├── Event-Handler Boundaries
│   │   ├── Avoiding Sync-over-Async
│   │   ├── Avoiding Fake Async APIs
│   │   └── CancellationToken API Design
│   │
│   ├── 28.04 CONTEXT CAPTURE & CONFIGUREAWAIT
│   │   ├── SynchronizationContext
│   │   ├── TaskScheduler
│   │   ├── Continuation Capture
│   │   ├── ConfigureAwait
│   │   ├── ConfigureAwait(true)
│   │   ├── ConfigureAwait(false)
│   │   ├── ConfigureAwaitOptions
│   │   ├── UI Thread Affinity
│   │   ├── Application Code
│   │   ├── Library Code
│   │   ├── Context-Free Environments
│   │   ├── ExecutionContext
│   │   └── Context Capture versus ExecutionContext Flow
│   │
│   ├── 28.05 COOPERATIVE CANCELLATION
│   │   ├── CancellationTokenSource
│   │   ├── CancellationToken
│   │   ├── IsCancellationRequested
│   │   ├── CanBeCanceled
│   │   ├── CancellationToken.None
│   │   ├── Cancel
│   │   ├── CancelAsync
│   │   ├── ThrowIfCancellationRequested
│   │   ├── OperationCanceledException
│   │   ├── TaskCanceledException
│   │   ├── Register
│   │   ├── CancellationTokenRegistration
│   │   ├── Passing Tokens through API Layers
│   │   └── Cooperative rather than Forced Termination
│   │
│   ├── 28.06 CANCELLATION LIFETIME & DEADLINES
│   │   ├── CancelAfter
│   │   ├── Linked CancellationTokenSource
│   │   ├── CreateLinkedTokenSource
│   │   ├── Caller Cancellation
│   │   ├── Internal Timeout
│   │   ├── Deadlines
│   │   ├── Cancellation Races
│   │   ├── Completion versus Cancellation
│   │   ├── Disposing CancellationTokenSource
│   │   ├── Disposing Registrations
│   │   ├── Cleanup after Cancellation
│   │   └── Partial Results
│   │
│   ├── 28.07 ASYNC STREAMS
│   │   ├── IAsyncEnumerable<T>
│   │   ├── IAsyncEnumerator<T>
│   │   ├── GetAsyncEnumerator
│   │   ├── MoveNextAsync
│   │   ├── Current
│   │   ├── DisposeAsync
│   │   ├── async Iterator Methods
│   │   ├── yield return
│   │   ├── yield break
│   │   ├── await foreach
│   │   ├── WithCancellation
│   │   ├── EnumeratorCancellationAttribute
│   │   ├── ConfigureAwait for Async Enumeration
│   │   ├── Incremental Consumption
│   │   ├── Streaming versus Materialization
│   │   ├── Early Exit
│   │   ├── Enumerator Disposal
│   │   └── Async Enumeration versus Parallel Processing
│   │
│   ├── 28.08 ASYNC RESOURCE MANAGEMENT
│   │   ├── IAsyncDisposable
│   │   ├── DisposeAsync
│   │   ├── await using
│   │   ├── Async Cleanup
│   │   ├── Resource Lifetime across Await Boundaries
│   │   ├── Exception-Safe Async Cleanup
│   │   └── Detailed Dispose Patterns → Group 06
│   │
│   ├── 28.09 PROGRESS & TIME
│   │   ├── IProgress<T>
│   │   ├── Progress<T>
│   │   ├── Progress Callbacks
│   │   ├── SynchronizationContext Capture
│   │   ├── Progress Frequency
│   │   ├── UI Responsiveness
│   │   ├── TimeProvider
│   │   ├── FakeTimeProvider Concepts
│   │   └── Deterministic Time-Based Testing
│   │
│   └── 28.10 ASYNC FAILURES, PITFALLS & TESTING
│       ├── Exceptions through await
│       ├── Exception Stack Behavior
│       ├── Result / Wait Blocking
│       ├── Sync-over-Async
│       ├── Context Deadlocks
│       ├── Thread-Pool Starvation
│       ├── async void Exceptions
│       ├── Async Lambdas with Action
│       ├── Lost Tasks
│       ├── Forgotten await
│       ├── Multiple Concurrent Operations
│       ├── Deterministic Async Tests
│       ├── Testing Success
│       ├── Testing Failure
│       ├── Testing Cancellation
│       └── Avoiding Arbitrary Delays in Tests
│
├── 29. THREADING
│   │
│   ├── 29.01 THREAD FOUNDATIONS
│   │   ├── Process versus Thread
│   │   ├── OS Threads
│   │   ├── Managed Threads
│   │   ├── Shared Process Memory
│   │   ├── Per-Thread Execution State
│   │   ├── Thread Stack
│   │   ├── Operating-System Scheduling
│   │   ├── Time Slicing
│   │   ├── Context Switching
│   │   ├── Thread Identity
│   │   ├── Thread Affinity
│   │   ├── Nondeterministic Interleaving
│   │   └── Oversubscription
│   │
│   ├── 29.02 THREAD CLASS
│   │   ├── Thread
│   │   ├── ThreadStart
│   │   ├── ParameterizedThreadStart
│   │   ├── Creating Threads
│   │   ├── Start
│   │   ├── Join
│   │   ├── IsAlive
│   │   ├── ManagedThreadId
│   │   ├── CurrentThread
│   │   ├── Name
│   │   ├── IsBackground
│   │   ├── Foreground Threads
│   │   ├── Background Threads
│   │   ├── Passing State
│   │   ├── Cooperative Shutdown
│   │   └── Thread Lifetime
│   │
│   ├── 29.03 THREAD EXECUTION CONTROLS
│   │   ├── Thread.Sleep
│   │   ├── Thread.Yield
│   │   ├── SpinWait
│   │   ├── SpinWait.SpinUntil
│   │   ├── Thread.SpinWait
│   │   ├── Blocking
│   │   ├── Spinning
│   │   ├── CPU Consumption
│   │   ├── ThreadPriority
│   │   ├── Priority Limitations
│   │   ├── ApartmentState
│   │   ├── STA / MTA
│   │   └── Timing/Priority Are Not Synchronization
│   │
│   ├── 29.04 THREAD POOL
│   │   ├── ThreadPool
│   │   ├── Worker Threads
│   │   ├── I/O Completion Threads
│   │   ├── QueueUserWorkItem
│   │   ├── UnsafeQueueUserWorkItem
│   │   ├── Reusing Threads
│   │   ├── Thread Injection
│   │   ├── Scheduling Heuristics
│   │   ├── Hill-Climbing Concepts
│   │   ├── Blocking and Starvation
│   │   ├── GetMinThreads / SetMinThreads
│   │   ├── GetMaxThreads / SetMaxThreads
│   │   ├── GetAvailableThreads
│   │   └── Measure before Tuning
│   │
│   ├── 29.05 SYNCHRONIZATIONCONTEXT
│   │   ├── SynchronizationContext
│   │   ├── Current
│   │   ├── Post
│   │   ├── Send
│   │   ├── UI Message Loops
│   │   ├── Dispatchers
│   │   ├── UI Thread Affinity
│   │   ├── Application-Model Differences
│   │   └── await Context Capture → Chapter 28
│   │
│   ├── 29.06 EXECUTIONCONTEXT & AMBIENT STATE
│   │   ├── ExecutionContext
│   │   ├── Context Capture
│   │   ├── Context Flow
│   │   ├── AsyncLocal<T>
│   │   ├── Logical Call Context
│   │   ├── Culture Flow
│   │   ├── Security / Principal Context
│   │   ├── Correlation Data
│   │   ├── SuppressFlow
│   │   ├── RestoreFlow
│   │   └── Hidden Ambient-State Dependencies
│   │
│   ├── 29.07 THREAD-LOCAL STORAGE
│   │   ├── ThreadLocal<T>
│   │   ├── ThreadStaticAttribute
│   │   ├── [ThreadStatic]
│   │   ├── Initialization
│   │   ├── Cleanup
│   │   ├── Thread-Pool Reuse
│   │   ├── Retained Values
│   │   ├── ThreadLocal<T> versus AsyncLocal<T>
│   │   └── Logical Async Flow versus Physical Thread State
│   │
│   └── 29.08 THREADING DESIGN & DIAGNOSTICS
│       ├── Dedicated Threads
│       ├── Thread-Pool Work
│       ├── Long-Lived Blocking Work
│       ├── Thread Affinity
│       ├── Native Components
│       ├── Thread Counts
│       ├── CPU Usage
│       ├── Blocking Stacks
│       ├── Deadlock
│       ├── Starvation
│       ├── Oversubscription
│       ├── Excessive Context Switching
│       └── Synchronization → Chapter 30
│
├── 30. SYNCHRONIZATION
│   │
│   ├── 30.01 MEMORY MODEL & SHARED-STATE CORRECTNESS
│   │   ├── Shared Mutable State
│   │   ├── Race Conditions
│   │   ├── Data Races
│   │   ├── Critical Sections
│   │   ├── Atomicity
│   │   ├── Visibility
│   │   ├── Ordering
│   │   ├── Memory Reordering
│   │   ├── Memory Barriers
│   │   ├── Happens-Before Concepts
│   │   ├── Read–Modify–Write
│   │   ├── Check-Then-Act Races
│   │   ├── Compound Invariants
│   │   ├── Thread Safety
│   │   └── Reducing Shared Mutable State
│   │
│   ├── 30.02 LOCK & MONITOR
│   │   ├── lock Keyword
│   │   ├── Mutual Exclusion
│   │   ├── Critical Sections
│   │   ├── Lock Objects
│   │   ├── Monitor
│   │   ├── Monitor.Enter
│   │   ├── Monitor.Exit
│   │   ├── Monitor.TryEnter
│   │   ├── Ownership
│   │   ├── Reentrancy
│   │   ├── Exception-Safe Release
│   │   ├── Lock Scope
│   │   ├── Contention
│   │   ├── Lock Granularity
│   │   ├── Avoiding Locks on Public Objects
│   │   └── await Cannot Be Used inside lock
│   │
│   ├── 30.03 CONDITION COORDINATION
│   │   ├── Monitor.Wait
│   │   ├── Monitor.Pulse
│   │   ├── Monitor.PulseAll
│   │   ├── Wait/Pulse Pattern
│   │   ├── Releasing and Reacquiring Monitor
│   │   ├── Condition Predicates
│   │   ├── Predicate Loops
│   │   ├── Spurious/Unrelated Wakeup Handling
│   │   ├── Notifications versus State
│   │   ├── Timeouts
│   │   └── Shutdown Conditions
│   │
│   ├── 30.04 SYSTEM.THREADING.LOCK
│   │   ├── System.Threading.Lock
│   │   ├── Dedicated Lock Objects
│   │   ├── EnterScope
│   │   ├── Scope-Based Release
│   │   ├── C# lock Integration
│   │   ├── Lock.Scope
│   │   ├── Ownership
│   │   ├── Reentrancy
│   │   └── Target Framework / Language Compatibility
│   │
│   ├── 30.05 SEMAPHORES & ASYNC GATES
│   │   ├── Semaphore
│   │   ├── SemaphoreSlim
│   │   ├── Initial Count
│   │   ├── Maximum Count
│   │   ├── Wait
│   │   ├── WaitAsync
│   │   ├── Release
│   │   ├── Permits
│   │   ├── Concurrency Limiting
│   │   ├── Cancellation
│   │   ├── Acquisition Timeout
│   │   ├── Async Gates
│   │   ├── Async Mutual Exclusion
│   │   └── Non-Reentrant Async Lock Patterns
│   │
│   ├── 30.06 MUTEXES, EVENTS & WAIT HANDLES
│   │   ├── Mutex
│   │   ├── Named Mutex
│   │   ├── Cross-Process Synchronization
│   │   ├── AbandonedMutexException
│   │   ├── WaitHandle
│   │   ├── AutoResetEvent
│   │   ├── ManualResetEvent
│   │   ├── ManualResetEventSlim
│   │   ├── EventWaitHandle
│   │   ├── WaitOne
│   │   ├── WaitAny
│   │   ├── WaitAll
│   │   ├── Set
│   │   ├── Reset
│   │   ├── SignalAndWait
│   │   └── Platform / Lifetime Constraints
│   │
│   ├── 30.07 READER–WRITER COORDINATION
│   │   ├── ReaderWriterLockSlim
│   │   ├── Read Locks
│   │   ├── Write Locks
│   │   ├── Upgradeable Read Locks
│   │   ├── EnterReadLock
│   │   ├── EnterWriteLock
│   │   ├── EnterUpgradeableReadLock
│   │   ├── TryEnter APIs
│   │   ├── Exit APIs
│   │   ├── LockRecursionPolicy
│   │   ├── Upgrade Rules
│   │   ├── Read-Heavy Workloads
│   │   ├── Contention
│   │   ├── Thread Affinity
│   │   └── Async Limitations
│   │
│   ├── 30.08 COUNTDOWN & PHASE COORDINATION
│   │   ├── CountdownEvent
│   │   ├── AddCount
│   │   ├── Signal
│   │   ├── Wait
│   │   ├── Barrier
│   │   ├── ParticipantCount
│   │   ├── AddParticipant
│   │   ├── RemoveParticipant
│   │   ├── SignalAndWait
│   │   ├── Post-Phase Actions
│   │   ├── Repeated Processing Phases
│   │   ├── Failure
│   │   ├── Cancellation
│   │   └── Blocking versus Task-Based Coordination
│   │
│   ├── 30.09 INTERLOCKED, VOLATILE & MEMORY ORDERING
│   │   ├── Interlocked
│   │   ├── Increment
│   │   ├── Decrement
│   │   ├── Add
│   │   ├── Exchange
│   │   ├── CompareExchange
│   │   ├── And / Or
│   │   ├── Compare-and-Swap (CAS)
│   │   ├── CAS Loops
│   │   ├── Volatile
│   │   ├── Volatile.Read
│   │   ├── Volatile.Write
│   │   ├── volatile Keyword
│   │   ├── MemoryBarrier
│   │   ├── Publication
│   │   ├── Visibility
│   │   ├── Memory Ordering
│   │   ├── Compound Operations
│   │   ├── Lock-Free Programming
│   │   └── ABA Problem
│   │
│   └── 30.10 SYNCHRONIZATION DESIGN & TESTING
│       ├── Deadlock
│       ├── Livelock
│       ├── Starvation
│       ├── Lock Ordering
│       ├── Nested Locks
│       ├── Lock Contention
│       ├── Priority Inversion
│       ├── Fairness
│       ├── False Sharing Concepts
│       ├── Avoiding External Calls under Locks
│       ├── Immutability as Synchronization Avoidance
│       ├── Stress Testing
│       ├── Controlled Interleaving
│       ├── Race Detection through Testing
│       ├── Diagnosing Blocked Threads
│       └── Choosing the Simplest Correct Primitive
│
└── 31. CHANNELS & PARALLELISM
    │
    ├── 31.01 PRODUCER–CONSUMER FOUNDATIONS
    │   ├── Producer
    │   ├── Consumer
    │   ├── Queue
    │   ├── Buffer
    │   ├── Pipeline
    │   ├── Work Distribution
    │   ├── Broadcasting
    │   ├── Fan-Out
    │   ├── Fan-In
    │   ├── Bounded Buffering
    │   ├── Unbounded Buffering
    │   ├── Backpressure
    │   ├── Overload
    │   ├── Throughput
    │   ├── Latency
    │   ├── Queue Depth
    │   └── In-Process versus Durable Messaging
    │
    ├── 31.02 CHANNEL FOUNDATIONS
    │   ├── System.Threading.Channels
    │   ├── Channel<T>
    │   ├── ChannelReader<T>
    │   ├── ChannelWriter<T>
    │   ├── Channel.CreateBounded
    │   ├── Channel.CreateUnbounded
    │   ├── BoundedChannelOptions
    │   ├── UnboundedChannelOptions
    │   ├── SingleReader
    │   ├── SingleWriter
    │   ├── AllowSynchronousContinuations
    │   ├── Multiple Producers
    │   ├── Multiple Consumers
    │   └── Reentrancy Considerations
    │
    ├── 31.03 READING & WRITING CHANNELS
    │   ├── WriteAsync
    │   ├── TryWrite
    │   ├── WaitToWriteAsync
    │   ├── ReadAsync
    │   ├── TryRead
    │   ├── WaitToReadAsync
    │   ├── ReadAllAsync
    │   ├── Completion
    │   ├── Cancellation while Waiting
    │   └── Availability versus Successful Operation
    │
    ├── 31.04 CHANNEL CAPACITY & BACKPRESSURE
    │   ├── Selecting Capacity
    │   ├── BoundedChannelFullMode
    │   ├── Wait
    │   ├── DropWrite
    │   ├── DropOldest
    │   ├── DropNewest
    │   ├── Lossless Processing
    │   ├── Loss-Tolerant Processing
    │   ├── Queue Memory
    │   ├── Active-Work Memory
    │   ├── Queue Pressure
    │   └── Dropped-Work Monitoring
    │
    ├── 31.05 CHANNEL COMPLETION & FAILURE
    │   ├── Complete
    │   ├── TryComplete
    │   ├── Completion Task
    │   ├── Normal Completion
    │   ├── Faulted Completion
    │   ├── Draining Buffered Items
    │   ├── Multiple Producer Completion
    │   ├── Consumer Failure
    │   ├── Producer Cancellation
    │   ├── Graceful Shutdown
    │   └── Immediate Abandonment
    │
    ├── 31.06 PIPELINE DESIGN
    │   ├── Multi-Stage Pipelines
    │   ├── Stage Capacity
    │   ├── Worker Counts
    │   ├── Backpressure between Stages
    │   ├── Fan-Out
    │   ├── Fan-In
    │   ├── Ordering
    │   ├── Result Reordering
    │   ├── Work Ownership
    │   ├── Error Policies
    │   ├── Retry Boundaries
    │   ├── Cancellation Propagation
    │   ├── Failure Propagation
    │   └── Graceful Pipeline Shutdown
    │
    ├── 31.07 TASK PARALLEL LIBRARY
    │   ├── Task Parallel Library (TPL)
    │   ├── Data Parallelism
    │   ├── Task Parallelism
    │   ├── Parallel Class
    │   ├── Parallel.Invoke
    │   ├── Parallel.For
    │   ├── Parallel.ForEach
    │   ├── ParallelOptions
    │   ├── MaxDegreeOfParallelism
    │   ├── CancellationToken
    │   ├── TaskScheduler
    │   └── ParallelLoopResult
    │
    ├── 31.08 PARALLEL LOOPS
    │   ├── Parallel.For
    │   ├── Parallel.ForEach
    │   ├── Range Partitioning
    │   ├── Data Partitioning
    │   ├── Thread-Local State
    │   ├── Local Initialization
    │   ├── Local Accumulation
    │   ├── Local Finalization
    │   ├── ParallelLoopState
    │   ├── Break
    │   ├── Stop
    │   ├── IsStopped
    │   ├── LowestBreakIteration
    │   ├── Cancellation
    │   ├── Exceptions
    │   ├── AggregateException
    │   ├── Shared-State Safety
    │   └── Scheduling Overhead
    │
    ├── 31.09 ASYNCHRONOUS PARALLEL PROCESSING
    │   ├── Parallel.ForEachAsync
    │   ├── IEnumerable<T> Sources
    │   ├── IAsyncEnumerable<T> Sources
    │   ├── Async Delegates
    │   ├── MaxDegreeOfParallelism
    │   ├── Bounded Concurrent I/O
    │   ├── Cancellation
    │   ├── Per-Item Failures
    │   ├── Result Collection
    │   ├── Output Ordering
    │   ├── Concurrency Limiting
    │   ├── Concurrency versus Rate Limiting
    │   └── CPU-Bound versus I/O-Bound Usage
    │
    ├── 31.10 PLINQ — PARALLEL LINQ
    │   ├── PLINQ Fundamentals
    │   ├── ParallelEnumerable
    │   ├── ParallelQuery<T>
    │   ├── AsParallel
    │   ├── Sequential LINQ versus PLINQ
    │   ├── Query Parallelization
    │   ├── Partitioning
    │   ├── Work Distribution
    │   ├── Parallel Query Operators
    │   ├── Parallel Projection
    │   ├── Parallel Filtering
    │   ├── Parallel Aggregation
    │   ├── Parallel Grouping
    │   ├── Parallel Ordering
    │   ├── AsOrdered
    │   ├── AsUnordered
    │   ├── Ordering Costs
    │   ├── WithDegreeOfParallelism
    │   ├── Degree of Parallelism
    │   ├── WithExecutionMode
    │   ├── ParallelExecutionMode
    │   │   ├── Default
    │   │   └── ForceParallelism
    │   ├── WithMergeOptions
    │   ├── ParallelMergeOptions
    │   │   ├── Default
    │   │   ├── NotBuffered
    │   │   ├── AutoBuffered
    │   │   └── FullyBuffered
    │   ├── Merge Behavior
    │   ├── Streaming Results
    │   ├── Buffered Results
    │   ├── ForAll
    │   ├── ForAll versus foreach
    │   ├── WithCancellation
    │   ├── CancellationToken
    │   ├── OperationCanceledException
    │   ├── Exception Aggregation
    │   ├── AggregateException
    │   ├── Multiple Worker Failures
    │   ├── Thread Safety
    │   ├── Side Effects
    │   ├── Shared Mutable State
    │   ├── Associative Aggregations
    │   ├── Commutative Operations
    │   ├── Custom Parallel Aggregation
    │   ├── Sequential Fallback
    │   ├── AsSequential
    │   ├── Parallel-to-Sequential Boundaries
    │   ├── Load Balancing
    │   ├── Partitioning Costs
    │   ├── Merge Costs
    │   ├── Ordering Costs
    │   ├── Small-Input Overhead
    │   ├── CPU-Bound Workloads
    │   ├── Expensive Per-Element Operations
    │   ├── When PLINQ Improves Performance
    │   ├── When PLINQ Becomes Slower
    │   ├── PLINQ versus Normal LINQ
    │   ├── PLINQ versus Parallel.ForEach
    │   ├── PLINQ versus Task.WhenAll
    │   ├── Benchmarking PLINQ
    │   └── Measuring before Parallelizing
    │
    ├── 31.11 PARTITIONING
    │   ├── Partitioning Fundamentals
    │   ├── Static Partitioning
    │   ├── Dynamic Partitioning
    │   ├── Range Partitioning
    │   ├── Chunk Partitioning
    │   ├── Partitioner<T>
    │   ├── Partitioner.Create
    │   ├── OrderablePartitioner<T>
    │   ├── Load Balancing
    │   ├── Uneven Workloads
    │   ├── Partition Size
    │   └── Partitioning Overhead
    │
    ├── 31.12 CONCURRENT COLLECTIONS & ALTERNATIVES
    │   ├── System.Collections.Concurrent
    │   ├── ConcurrentDictionary<TKey,TValue>
    │   ├── ConcurrentQueue<T>
    │   ├── ConcurrentStack<T>
    │   ├── ConcurrentBag<T>
    │   ├── BlockingCollection<T>
    │   ├── IProducerConsumerCollection<T>
    │   ├── Atomic Collection Operations
    │   ├── Thread-Safe API versus Workflow Correctness
    │   ├── BlockingCollection versus Channel<T>
    │   ├── Task.WhenAll versus Worker Pools
    │   ├── Channels versus Concurrent Collections
    │   ├── TPL Dataflow
    │   └── Detailed Collection APIs → Group 05
    │
    ├── 31.13 CONCURRENCY DESIGN PATTERNS
    │   ├── Producer–Consumer
    │   ├── Worker Pool
    │   ├── Pipeline
    │   ├── Fan-Out / Fan-In
    │   ├── Fork–Join
    │   ├── Scatter–Gather
    │   ├── Bounded Concurrency
    │   ├── Work Queue
    │   ├── Immutable Snapshot
    │   ├── Thread Confinement
    │   ├── Lock Striping Concepts
    │   ├── Backpressure
    │   ├── Graceful Shutdown
    │   └── Structured Ownership of Concurrent Work
    │
    └── 31.14 PRACTICAL CONCURRENCY VERIFICATION
        ├── Build a Bounded Producer–Consumer Pipeline
        ├── Build a Multi-Stage Channel Pipeline
        ├── Build a Worker Pool
        ├── Run CPU Work with Parallel.ForEach
        ├── Run Async I/O with Parallel.ForEachAsync
        ├── Convert Sequential LINQ to PLINQ
        ├── Compare LINQ versus PLINQ Performance
        ├── Verify Maximum Concurrent Operations
        ├── Verify Ordering Requirements
        ├── Test Slow Producers
        ├── Test Slow Consumers
        ├── Test Full Queues
        ├── Test Cancellation
        ├── Test Multiple Worker Failures
        ├── Test Graceful Shutdown
        ├── Verify No Lost Work
        ├── Verify No Duplicate Work
        ├── Verify No Abandoned Tasks
        ├── Stress-Test Shared State
        ├── Measure CPU Utilization
        ├── Measure Allocations
        ├── Measure Throughput
        ├── Measure Latency
        ├── Measure Tail Latency
        ├── Measure Queue Depth
        ├── Measure Lock Contention
        └── Choose Async, Tasks, Threads, Parallel Loops,
            PLINQ, Channels, or Synchronization Correctly