🟦 GROUP 06 — EXCEPTIONS, DIAGNOSTICS & RESOURCE MANAGEMENT
│
├── 23. EXCEPTION HANDLING
│   │
│   ├── 23.01 ERRORS AND EXCEPTIONS
│   │   ├── Compile-Time Errors, Runtime Failures, and Logic Errors
│   │   ├── Exceptions versus Expected Business Outcomes
│   │   ├── System.Exception and the Exception Hierarchy
│   │   ├── Exception Propagation and Stack Unwinding
│   │   └── Recoverable Failures versus Process-Level Failures
│   │
│   ├── 23.02 STANDARD EXCEPTION TYPES
│   │   ├── ArgumentException, ArgumentNullException, ArgumentOutOfRangeException
│   │   ├── InvalidOperationException and NotSupportedException
│   │   ├── FormatException, OverflowException, and InvalidCastException
│   │   ├── NullReferenceException and IndexOutOfRangeException
│   │   ├── IOException, UnauthorizedAccessException, and ObjectDisposedException
│   │   └── OperationCanceledException and TaskCanceledException
│   │
│   ├── 23.03 TRY, CATCH, AND FINALLY
│   │   ├── Protecting Operations with try
│   │   ├── Catching Specific Exception Types
│   │   ├── Multiple catch Blocks and Catch Ordering
│   │   ├── Nested Exception Handling
│   │   ├── finally Execution during Normal and Exceptional Exit
│   │   └── Cleanup Guarantees and Process-Termination Limits
│   │
│   ├── 23.04 THROWING AND RETHROWING
│   │   ├── Creating and Throwing Exceptions
│   │   ├── throw Statements and throw Expressions
│   │   ├── Rethrowing with throw
│   │   ├── Why throw ex Changes Stack-Trace Information
│   │   ├── Wrapping Exceptions with InnerException
│   │   └── ExceptionDispatchInfo and Preserving Exception Context
│   │
│   ├── 23.05 EXCEPTION FILTERS
│   │   ├── catch Filters with when
│   │   ├── Selecting Handlers by Exception Details
│   │   ├── Filter Evaluation before Stack Unwinding
│   │   ├── Filters versus Conditions inside catch
│   │   ├── Exceptions Thrown during Filter Evaluation
│   │   └── Avoiding Side Effects in Filters
│   │
│   ├── 23.06 CUSTOM EXCEPTIONS
│   │   ├── When a Custom Exception Is Useful
│   │   ├── Choosing a Base Exception Type
│   │   ├── Naming, Constructors, and Messages
│   │   ├── Inner Exceptions and Structured Context
│   │   ├── Public Exception Contracts
│   │   └── Avoiding Redundant Types and Sensitive Information
│   │
│   ├── 23.07 INSPECTING EXCEPTION INFORMATION
│   │   ├── Message, StackTrace, TargetSite, and Source
│   │   ├── InnerException and GetBaseException
│   │   ├── Data and Additional Context
│   │   ├── Exception.ToString versus Message Alone
│   │   ├── AggregateException and Multiple Failures
│   │   └── Preserving Diagnostic Detail without Exposing Secrets
│   │
│   ├── 23.08 ASYNC EXCEPTIONS AND CANCELLATION
│   │   ├── Exceptions Stored in Faulted Tasks
│   │   ├── Exception Propagation through await
│   │   ├── Task.WhenAll and Multiple Failures
│   │   ├── await versus Wait and Result
│   │   ├── async void and Unobserved Work
│   │   ├── Cooperative Cancellation versus Operation Failure
│   │   └── Detailed Async Execution → Concurrency Group
│   │
│   ├── 23.09 EXCEPTION BOUNDARIES AND RECOVERY
│   │   ├── Handling Failures Where Recovery Is Possible
│   │   ├── Translating Infrastructure Failures into Application Outcomes
│   │   ├── Preserving State and Invariants after Failure
│   │   ├── Cleanup Failures That Hide an Original Exception
│   │   ├── Avoiding Empty catch Blocks and Duplicate Logging
│   │   └── Retry Eligibility and Idempotency → Resilience Group
│   │
│   └── 23.10 TESTING EXCEPTION BEHAVIOR
│       ├── Verifying Exception Types and Parameter Names
│       ├── Testing Inner Exceptions and Failure Context
│       ├── Testing Async Failures and Cancellation
│       ├── Verifying Cleanup on Exceptional Paths
│       ├── Verifying State after a Failed Operation
│       └── Avoiding Brittle Assertions against Framework Messages
│
├── 24. RESOURCE MANAGEMENT
│   │
│   ├── 24.01 RESOURCES AND OWNERSHIP
│   │   ├── Managed Memory versus External Resources
│   │   ├── Files, Streams, Sockets, Connections, and Native Handles
│   │   ├── Owned, Borrowed, Shared, and Transferred Resources
│   │   ├── Resource Lifetime versus Object Lifetime
│   │   └── Why Garbage Collection Does Not Replace Disposal
│   │
│   ├── 24.02 IDISPOSABLE
│   │   ├── The Dispose Contract
│   │   ├── Implementing Deterministic Cleanup
│   │   ├── Disposing Owned Child Resources
│   │   ├── Repeated Disposal and Idempotency
│   │   ├── Disposed State and ObjectDisposedException
│   │   └── Disposal versus Thread Safety
│   │
│   ├── 24.03 USING STATEMENTS AND DECLARATIONS
│   │   ├── using Blocks
│   │   ├── using Declarations
│   │   ├── Scope and Disposal Timing
│   │   ├── Multiple Resources and Reverse Disposal Order
│   │   ├── Cleanup during Exceptions and Early Returns
│   │   └── Returning a Resource That Has Already Been Disposed
│   │
│   ├── 24.04 THE DISPOSE PATTERN
│   │   ├── Simple Disposal in Sealed Classes
│   │   ├── Extensible Disposal in Inheritable Classes
│   │   ├── Dispose(bool disposing)
│   │   ├── Base-Class and Derived-Class Cleanup
│   │   ├── Partial Initialization and Constructor Failures
│   │   └── Choosing the Simplest Pattern That Matches Ownership
│   │
│   ├── 24.05 FINALIZERS AND SAFEHANDLE
│   │   ├── Finalization as a Nondeterministic Fallback
│   │   ├── When Direct Native Ownership Requires Special Handling
│   │   ├── SafeHandle and Native Handle Encapsulation
│   │   ├── GC.SuppressFinalize
│   │   ├── Avoiding Dependencies on Other Finalizable Objects
│   │   └── Runtime Finalization Mechanics → Group 03
│   │
│   ├── 24.06 ASYNCHRONOUS DISPOSAL
│   │   ├── IAsyncDisposable and DisposeAsync
│   │   ├── ValueTask-Based Cleanup
│   │   ├── await using Statements and Declarations
│   │   ├── Asynchronous Flush and Resource Release
│   │   ├── Implementing Both Disposal Interfaces
│   │   └── Avoiding Blocking Bridges between Async and Sync Cleanup
│   │
│   ├── 24.07 OWNERSHIP ACROSS API BOUNDARIES
│   │   ├── Resource Ownership in Parameters and Return Values
│   │   ├── leaveOpen and Wrapper Objects
│   │   ├── Lazy Enumeration over Disposable Resources
│   │   ├── Resources Used by Background or Async Operations
│   │   ├── Dependency-Injection Container Ownership
│   │   └── Avoiding Disposal of Shared Dependencies
│   │
│   ├── 24.08 POOLS, LEASES, AND CALLBACK RESOURCES
│   │   ├── Returning Rented Buffers and Pooled Objects
│   │   ├── Leases and Ownership Tokens
│   │   ├── CancellationTokenSource and Token Registrations
│   │   ├── Timer and Callback Lifetime
│   │   ├── Event Subscriptions and Unsubscription
│   │   └── Preventing Use after Return, Disposal, or Unsubscription
│   │
│   └── 24.09 RESOURCE LIFETIME TESTING
│       ├── Verify Cleanup on Success, Failure, and Cancellation
│       ├── Verify Disposal Order
│       ├── Verify Repeated Disposal
│       ├── Verify Borrowed Resources Remain Usable
│       ├── Detect Handle, Connection, and Subscription Leaks
│       └── Investigate Retention and Native Resource Growth
│
├── 25. DIAGNOSTICS
│   │
│   ├── 25.01 DIAGNOSTIC FOUNDATIONS
│   │   ├── Diagnostics versus Debugging versus Observability
│   │   ├── Logs, Events, Traces, Metrics, and Dumps
│   │   ├── Development-Time and Production-Time Diagnostics
│   │   ├── Instrumentation Producers and Consumers
│   │   └── Diagnostic Cost, Data Sensitivity, and Collection Scope
│   │
│   ├── 25.02 DEBUG AND TRACE
│   │   ├── System.Diagnostics.Debug
│   │   ├── System.Diagnostics.Trace
│   │   ├── Write, WriteLine, Fail, and Diagnostic Messages
│   │   ├── DEBUG and TRACE Conditional Compilation
│   │   ├── Trace Listeners and Output Destinations Where Supported
│   │   └── Diagnostic Output versus Application Logging
│   │
│   ├── 25.03 DEBUGGER APIs
│   │   ├── Debugger.IsAttached
│   │   ├── Debugger.Break and Debugger.Launch
│   │   ├── DebuggerDisplay and DebuggerTypeProxy
│   │   ├── DebuggerBrowsable
│   │   ├── DebuggerStepThrough and Related Attributes
│   │   └── Avoiding Side Effects during Debugger Evaluation
│   │
│   ├── 25.04 STACK AND CALL-SITE INFORMATION
│   │   ├── StackTrace and StackFrame
│   │   ├── Debugging Symbols and Source Locations
│   │   ├── Inlining and Optimized Stack Traces
│   │   ├── CallerMemberName, CallerFilePath, and CallerLineNumber
│   │   ├── CallerArgumentExpression
│   │   └── Performance and Privacy of Captured Context
│   │
│   ├── 25.05 DIAGNOSTICSOURCE AND DIAGNOSTICLISTENER
│   │   ├── Named Diagnostic Events
│   │   ├── DiagnosticSource and DiagnosticListener
│   │   ├── Publishing Structured Event Payloads
│   │   ├── Checking Whether a Listener Is Enabled
│   │   ├── Subscribing and Disposing Subscriptions
│   │   └── Instrumenting Library Operations without Choosing a Backend
│   │
│   ├── 25.06 ACTIVITY AND ACTIVITYSOURCE
│   │   ├── ActivitySource and ActivityListener
│   │   ├── Starting, Stopping, and Disposing Activities
│   │   ├── Parent–Child Relationships and Activity.Current
│   │   ├── Trace IDs, Span IDs, and ActivityContext
│   │   ├── Tags, Events, Links, Status, and Baggage
│   │   ├── Sampling and Activities That Are Not Created
│   │   └── Distributed Tracing Pipelines → Observability Group
│   │
│   ├── 25.07 EVENTSOURCE AND EVENTLISTENER
│   │   ├── Structured Runtime and Application Events
│   │   ├── Event Names, IDs, Levels, Keywords, and Payloads
│   │   ├── Creating Custom EventSource Providers
│   │   ├── Consuming Events with EventListener
│   │   ├── EventPipe and Platform-Specific Collection Mechanisms
│   │   └── Event Compatibility and Instrumentation Overhead
│   │
│   ├── 25.08 COUNTERS AND METRIC INSTRUMENTATION
│   │   ├── EventCounter and IncrementingEventCounter
│   │   ├── PollingCounter and IncrementingPollingCounter
│   │   ├── Counter Names, Units, and Sampling Intervals
│   │   ├── System.Diagnostics.Metrics Overview
│   │   ├── Meter, Counter, Histogram, and Observable Instruments
│   │   └── Metric Design and Export → Observability Group
│   │
│   └── 25.09 PRACTICAL INSTRUMENTATION
│       ├── Instrument Operation Duration, Outcomes, and Failures
│       ├── Correlate Related Operations
│       ├── Avoid Secrets and Unbounded Diagnostic Payloads
│       ├── Avoid Expensive Work when Instrumentation Is Disabled
│       ├── Verify Events and Activities with Test Listeners
│       └── Runtime Collection and Analysis Tools → Diagnostics & Debugging Group
│
└── 26. ASSERTIONS & CONTRACTS
    │
    ├── 26.01 CONTRACT FOUNDATIONS
    │   ├── Preconditions
    │   ├── Postconditions
    │   ├── Object and Domain Invariants
    │   ├── Caller Responsibilities versus Callee Guarantees
    │   └── Compile-Time Contracts versus Runtime Checks
    │
    ├── 26.02 ASSERTIONS
    │   ├── Debug.Assert and Debug.Fail
    │   ├── Trace.Assert and Trace.Fail
    │   ├── Conditional Compilation and Assertion Availability
    │   ├── Internal Assumptions versus External Input
    │   ├── Assertion Side Effects and Removed Calls
    │   └── Why Assertions Do Not Replace Runtime Validation
    │
    ├── 26.03 ARGUMENT VALIDATION
    │   ├── ArgumentException and Parameter Names
    │   ├── ArgumentNullException.ThrowIfNull
    │   ├── ArgumentException.ThrowIfNullOrEmpty and ThrowIfNullOrWhiteSpace
    │   ├── ArgumentOutOfRangeException Throw Helpers
    │   ├── Bounds, Ranges, Counts, and Cross-Parameter Constraints
    │   └── Selecting the Exception That Matches the Invalid Argument
    │
    ├── 26.04 GUARD CLAUSES
    │   ├── Early Rejection of Invalid Inputs
    │   ├── Reducing Nested Conditions
    │   ├── Guard Ordering and Dependent Checks
    │   ├── Reusable Guards versus Unnecessary Abstraction
    │   ├── Clear Failure Messages and Parameter Identification
    │   └── Validate before Mutating State or Acquiring Resources
    │
    ├── 26.05 STATE AND LIFECYCLE VALIDATION
    │   ├── Valid Arguments versus Invalid Object State
    │   ├── InvalidOperationException
    │   ├── ObjectDisposedException and Disposed-State Checks
    │   ├── Valid State Transitions
    │   ├── Preserving Invariants across Mutations
    │   └── Concurrency Races between Checking and Acting
    │
    ├── 26.06 NULLABILITY AND ANALYSIS CONTRACTS
    │   ├── Nullable Reference Annotations
    │   ├── AllowNull and DisallowNull
    │   ├── MaybeNull and NotNull
    │   ├── NotNullWhen and MaybeNullWhen
    │   ├── NotNullIfNotNull and MemberNotNull
    │   ├── DoesNotReturn and DoesNotReturnIf
    │   └── Compiler Analysis Hints versus Runtime Enforcement
    │
    ├── 26.07 VALIDATION PATTERNS
    │   ├── Input Format Validation
    │   ├── Domain and Business-Rule Validation
    │   ├── Boundary Validation versus Internal Invariants
    │   ├── Fail-Fast versus Accumulated Validation Errors
    │   ├── Try Patterns and Explicit Validation Results
    │   ├── Normalization versus Rejecting Invalid Input
    │   └── Validation versus Authorization and Sanitization
    │
    └── 26.08 CONTRACT TESTING AND REVIEW
        ├── Valid, Invalid, Empty, Null, and Boundary Inputs
        ├── Verify Preconditions and Postconditions
        ├── Verify Invariants after Successful and Failed Operations
        ├── Verify Parameter Names and Failure Categories
        ├── Property-Based Tests for General Rules
        ├── Review Changes to Public Validation Behavior
        └── Document Ownership, Nullability, Cancellation, and Failure Contracts