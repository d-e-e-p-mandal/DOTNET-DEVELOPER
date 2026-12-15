🟩 GROUP 05 — .NET BASE CLASS LIBRARIES
│
├── 19. SYSTEM CORE APIs
│   │
│   ├── 19.01 BCL FOUNDATIONS
│   │   ├── Base Class Library and Its Responsibilities
│   │   ├── Namespaces, Assemblies, Types, and Members
│   │   ├── System Namespace and Common API Families
│   │   ├── Built-In Language Types versus Library Types
│   │   └── Finding APIs, Overloads, and Platform Requirements
│   │
│   ├── 19.02 OBJECT AND TYPE
│   │   ├── System.Object as a Common Base Type
│   │   ├── Equals and ReferenceEquals
│   │   ├── GetHashCode and Equality Contracts
│   │   ├── ToString and Object Representation
│   │   └── GetType, typeof, and Runtime Type Information
│   │
│   ├── 19.03 NUMBERS AND MATHEMATICS
│   │   ├── Math and MathF
│   │   ├── Abs, Min, Max, Clamp, Sign, and DivRem
│   │   ├── Ceiling, Floor, Truncate, and Round
│   │   ├── Powers, Roots, Logarithms, and Trigonometry
│   │   ├── BigInteger and Complex
│   │   └── Precision, Overflow, NaN, Infinity, and Rounding Policies
│   │
│   ├── 19.04 CONVERSION AND PARSING
│   │   ├── Convert APIs versus Language Casts
│   │   ├── Parse and TryParse
│   │   ├── Numeric, Boolean, Date, and Identifier Conversion
│   │   ├── Culture-Sensitive versus Invariant Parsing
│   │   ├── NumberStyles and Parsing Rules
│   │   └── Invalid Input, Overflow, and Safe Conversion Boundaries
│   │
│   ├── 19.05 DATE AND TIME TYPES
│   │   ├── DateTime and DateTimeKind
│   │   ├── DateTimeOffset and UTC Offsets
│   │   ├── DateOnly and TimeOnly
│   │   ├── TimeSpan and Duration Arithmetic
│   │   ├── Construction, Comparison, Addition, and Subtraction
│   │   └── Choosing Types for Instants, Dates, Times, and Durations
│   │
│   ├── 19.06 TIME ZONES AND TIME MEASUREMENT
│   │   ├── UTC, Local Time, and Unspecified Time
│   │   ├── TimeZoneInfo and Time-Zone Conversion
│   │   ├── Daylight Saving and Ambiguous or Invalid Local Times
│   │   ├── Stopwatch and Elapsed-Time Measurement
│   │   ├── TimeProvider and Testable Clock Dependencies
│   │   └── Wall-Clock Time versus Monotonic Elapsed Time
│   │
│   ├── 19.07 IDENTIFIERS AND RESOURCE ADDRESSES
│   │   ├── Guid Creation, Parsing, Formatting, and Equality
│   │   ├── Identifier Uniqueness versus Ordering Requirements
│   │   ├── Uri and UriBuilder
│   │   ├── Absolute and Relative URIs
│   │   ├── URI Components, Escaping, and Normalization
│   │   └── Valid URI Syntax versus Trusted or Reachable Destinations
│   │
│   ├── 19.08 RANDOM VALUES
│   │   ├── Random and Random.Shared
│   │   ├── Integer, Floating-Point, and Byte Generation
│   │   ├── Seeds and Reproducible Tests
│   │   ├── Range Boundaries and Distribution Basics
│   │   ├── Thread-Safety Considerations
│   │   └── Simulation Randomness versus Cryptographic Randomness
│   │
│   ├── 19.09 CONSOLE AND GLOBALIZATION APIs
│   │   ├── Console Input, Output, and Error Streams
│   │   ├── ReadLine, ReadKey, Write, and WriteLine
│   │   ├── Redirected versus Interactive Execution
│   │   ├── CultureInfo and InvariantCulture
│   │   ├── CurrentCulture versus CurrentUICulture
│   │   └── ResourceManager and Localized Resources
│   │
│   └── 19.10 SUPPORTING UTILITY TYPES
│       ├── Lazy<T> and Deferred Initialization
│       ├── Lazy Initialization Modes and Exception Behavior
│       ├── Index and Range
│       ├── Version and Version Comparison
│       ├── BitConverter and Endianness
│       └── BinaryPrimitives for Explicit Binary Representation
│
├── 20. COLLECTIONS
│   │
│   ├── 20.01 COLLECTION FOUNDATIONS
│   │   ├── Collections, Elements, Keys, and Values
│   │   ├── Generic versus Nongeneric Collections
│   │   ├── Count, Length, Capacity, and Growth
│   │   ├── Ordered, Sorted, Indexed, and Unique Collections
│   │   ├── Mutable Collections and Readonly Access
│   │   └── Enumeration and Modification Rules
│   │
│   ├── 20.02 COLLECTION INTERFACES
│   │   ├── IEnumerable<T> and IEnumerator<T>
│   │   ├── ICollection<T> and IList<T>
│   │   ├── IDictionary<TKey, TValue> and ISet<T>
│   │   ├── IReadOnlyCollection<T> and IReadOnlyList<T>
│   │   ├── IReadOnlyDictionary<TKey, TValue>
│   │   └── Choosing Interfaces for Parameters and Return Values
│   │
│   ├── 20.03 ARRAYS
│   │   ├── Single-Dimensional Arrays
│   │   ├── Multidimensional and Jagged Arrays
│   │   ├── Length, Rank, Bounds, and Default Elements
│   │   ├── Copy, Clear, Fill, and Resize
│   │   ├── Sort, Reverse, IndexOf, and BinarySearch
│   │   └── Shallow Copies and Reference-Type Elements
│   │
│   ├── 20.04 LISTS AND LINKED LISTS
│   │   ├── List<T> and Dynamic Capacity
│   │   ├── Adding, Inserting, Updating, and Removing Elements
│   │   ├── Searching, Sorting, and Range Operations
│   │   ├── LinkedList<T> and LinkedListNode<T>
│   │   ├── Node Insertion and Removal
│   │   └── Indexing Costs versus Node-Based Operations
│   │
│   ├── 20.05 DICTIONARIES
│   │   ├── Dictionary<TKey, TValue>
│   │   ├── Adding, Updating, Removing, and Retrieving Entries
│   │   ├── TryGetValue, TryAdd, and ContainsKey
│   │   ├── Keys, Values, and KeyValuePair
│   │   ├── Duplicate Keys and Missing Keys
│   │   └── Capacity, Hashing, Collisions, and Lookup Costs
│   │
│   ├── 20.06 SETS AND SORTED COLLECTIONS
│   │   ├── HashSet<T> and SortedSet<T>
│   │   ├── Uniqueness, Membership, and Set Operations
│   │   ├── Subsets, Supersets, Overlap, and Set Equality
│   │   ├── SortedDictionary<TKey, TValue>
│   │   ├── SortedList<TKey, TValue>
│   │   └── Sorted Order versus Insertion and Lookup Performance
│   │
│   ├── 20.07 QUEUES, STACKS, AND PRIORITY QUEUES
│   │   ├── Queue<T> and FIFO Processing
│   │   ├── Stack<T> and LIFO Processing
│   │   ├── Enqueue, Dequeue, Push, Pop, and Peek
│   │   ├── Try-Based Operations on Empty Collections
│   │   ├── PriorityQueue<TElement, TPriority>
│   │   └── Priority Comparers, Equal Priorities, and Tie-Breaking
│   │
│   ├── 20.08 EQUALITY AND ORDERING
│   │   ├── EqualityComparer<T> and Comparer<T>
│   │   ├── IEquatable<T> and IComparable<T>
│   │   ├── Custom Equality and Ordering Comparers
│   │   ├── StringComparer and Case-Insensitive Keys
│   │   ├── Equality and Hash-Code Consistency
│   │   └── Mutable Keys and Broken Collection Assumptions
│   │
│   ├── 20.09 READONLY, IMMUTABLE, AND FROZEN COLLECTIONS
│   │   ├── Readonly Interfaces and ReadOnlyCollection<T>
│   │   ├── Readonly Views versus Immutable Storage
│   │   ├── ImmutableArray, ImmutableList, and ImmutableDictionary
│   │   ├── Immutable Sets, Queues, and Stacks
│   │   ├── Builders, Structural Sharing, and Update Costs
│   │   └── FrozenDictionary and FrozenSet for Read-Heavy Workloads
│   │
│   ├── 20.10 CONCURRENT COLLECTIONS
│   │   ├── ConcurrentDictionary<TKey, TValue>
│   │   ├── ConcurrentQueue<T>, ConcurrentStack<T>, and ConcurrentBag<T>
│   │   ├── Atomic Operations versus Multi-Step Workflows
│   │   ├── GetOrAdd and AddOrUpdate Factory Execution
│   │   ├── Enumeration Behavior under Concurrent Modification
│   │   └── BlockingCollection<T> and Producer–Consumer Boundaries
│   │
│   ├── 20.11 OBSERVABLE AND SPECIALIZED COLLECTIONS
│   │   ├── ObservableCollection<T>
│   │   ├── Collection-Change versus Item-Property Notifications
│   │   ├── ReadOnlyObservableCollection<T>
│   │   ├── UI-Thread Requirements and Reentrancy
│   │   ├── BitArray
│   │   └── Nongeneric Collections for Legacy Interoperability
│   │
│   └── 20.12 COLLECTION SELECTION AND PERFORMANCE
│       ├── Big-O Costs for Lookup, Insertion, Removal, and Iteration
│       ├── Memory Overhead and Allocation Behavior
│       ├── Choosing Capacity and Avoiding Repeated Growth
│       ├── Choosing Arrays, Lists, Dictionaries, Sets, or Trees
│       ├── Thread Safety and Ownership Contracts
│       └── Measuring with Realistic Data and Access Patterns
│
├── 21. TEXT & REGEX
│   │
│   ├── 21.01 STRING OPERATIONS
│   │   ├── String Immutability and Shared References
│   │   ├── Null, Empty, and Whitespace-Only Strings
│   │   ├── Indexing, Length, and Character Access
│   │   ├── Searching, Replacing, Trimming, Splitting, and Joining
│   │   ├── Substrings and Allocation Costs
│   │   └── String Interning and Its Limits
│   │
│   ├── 21.02 STRING COMPARISON
│   │   ├── Ordinal versus Linguistic Comparison
│   │   ├── Case-Sensitive and Case-Insensitive Comparison
│   │   ├── StringComparison and StringComparer
│   │   ├── Culture-Sensitive Sorting and Searching
│   │   ├── Comparing Identifiers, Protocol Values, and User-Facing Text
│   │   └── Why Case Conversion Is Not a Universal Comparison Strategy
│   │
│   ├── 21.03 STRING BUILDING
│   │   ├── StringBuilder and Mutable Character Buffers
│   │   ├── Append, AppendLine, AppendFormat, Insert, Remove, and Replace
│   │   ├── Length and Capacity
│   │   ├── Repeated Concatenation versus StringBuilder
│   │   ├── Reusing Buffers and Retained Capacity
│   │   └── Choosing Simple Strings for Small Fixed Expressions
│   │
│   ├── 21.04 FORMATTING AND PARSING
│   │   ├── Composite Formatting and Interpolation
│   │   ├── Standard and Custom Numeric Format Strings
│   │   ├── Date, Time, Duration, and Identifier Formats
│   │   ├── IFormatProvider and Culture Selection
│   │   ├── Exact Parsing and Round-Trip Formats
│   │   └── Human-Readable Display versus Machine-Readable Data
│   │
│   ├── 21.05 UNICODE
│   │   ├── Unicode Code Points and Scalar Values
│   │   ├── UTF-16 Code Units and Surrogate Pairs
│   │   ├── char versus Rune
│   │   ├── Combining Characters and Grapheme Clusters
│   │   ├── StringInfo and Text Elements
│   │   └── Character Counts versus Code-Unit and Byte Counts
│   │
│   ├── 21.06 ENCODING AND DECODING
│   │   ├── Encoding APIs
│   │   ├── UTF-8, UTF-16, UTF-32, and ASCII
│   │   ├── Byte Order and Byte Order Marks
│   │   ├── Converting between Strings and Bytes
│   │   ├── Encoder and Decoder State across Partial Buffers
│   │   └── Invalid Sequences, Replacement Fallbacks, and Strict Decoding
│   │
│   ├── 21.07 NORMALIZATION AND EFFICIENT PROCESSING
│   │   ├── Unicode Normalization Forms
│   │   ├── Equivalent Text with Different Binary Representations
│   │   ├── ReadOnlySpan<char> and Allocation-Aware Slicing
│   │   ├── Span-Based Parsing and Formatting
│   │   ├── UTF-8-Oriented Processing
│   │   └── Text Boundaries, Input Limits, and Data Integrity
│   │
│   ├── 21.08 REGEX LANGUAGE FOUNDATIONS
│   │   ├── Literals, Escaping, and Special Characters
│   │   ├── Character Classes and Unicode Categories
│   │   ├── Anchors and Word Boundaries
│   │   ├── Quantifiers and Alternation
│   │   ├── Greedy and Lazy Matching
│   │   └── Regex Patterns versus C# String-Literal Escaping
│   │
│   ├── 21.09 REGEX GROUPS AND ASSERTIONS
│   │   ├── Capturing and Noncapturing Groups
│   │   ├── Named Groups
│   │   ├── Captures and Repeated Groups
│   │   ├── Backreferences
│   │   ├── Positive and Negative Lookarounds
│   │   └── Atomic Groups and Backtracking Control
│   │
│   ├── 21.10 REGEX APIs AND OPTIONS
│   │   ├── Regex.IsMatch, Match, and Matches
│   │   ├── Match, MatchCollection, Group, and Capture
│   │   ├── Regex.Replace and MatchEvaluator
│   │   ├── Regex.Split
│   │   ├── IgnoreCase, Multiline, Singleline, and Other Options
│   │   └── Static Calls, Regex Instances, and Pattern Reuse
│   │
│   └── 21.11 REGEX PERFORMANCE AND VALIDATION
│       ├── Backtracking and Pathological Inputs
│       ├── Match Timeouts and Input-Size Limits
│       ├── Nonbacktracking Mode and Feature Restrictions
│       ├── Compiled Regex and Source-Generated Regex
│       ├── Positive, Negative, Boundary, and Adversarial Tests
│       └── Choosing String Operations or a Parser Instead of Regex
│
└── 22. SYSTEM APIs
    │
    ├── 22.01 ENVIRONMENT INFORMATION
    │   ├── Environment Class
    │   ├── Current Directory and Application Base Directory
    │   ├── Machine, User, and Processor Information
    │   ├── Special Folders and Platform Differences
    │   ├── NewLine and Process-Level Information
    │   └── Environmental Assumptions in Portable Applications
    │
    ├── 22.02 ENVIRONMENT VARIABLES
    │   ├── Reading and Writing Variables
    │   ├── Process, User, and Machine Scope Where Supported
    │   ├── Variable Inheritance by Child Processes
    │   ├── Missing, Empty, and Invalid Values
    │   ├── Platform-Specific Naming and Case Behavior
    │   └── Configuration Boundaries and Secret Exposure
    │
    ├── 22.03 COMMAND-LINE INPUT AND PROCESS EXIT
    │   ├── Application Arguments
    │   ├── Shell Tokenization and Quoting
    │   ├── Argument Validation
    │   ├── Exit Codes and Automation Contracts
    │   ├── Normal Return versus Immediate Process Termination
    │   └── Cancellation and Graceful Shutdown
    │
    ├── 22.04 STARTING EXTERNAL PROCESSES
    │   ├── Process and ProcessStartInfo
    │   ├── Executable Paths and Working Directories
    │   ├── ArgumentList versus Manually Constructed Arguments
    │   ├── UseShellExecute and Shell Execution
    │   ├── Child-Process Environment Variables
    │   └── Command Injection and Trusted Executable Selection
    │
    ├── 22.05 PROCESS INPUT AND OUTPUT
    │   ├── Standard Input, Output, and Error
    │   ├── Redirecting and Capturing Streams
    │   ├── Synchronous versus Asynchronous Reads
    │   ├── Avoiding Deadlocks from Filled Output Buffers
    │   ├── Text Encoding and Partial Output
    │   └── Large Output, Streaming, and Memory Limits
    │
    ├── 22.06 PROCESS LIFECYCLE
    │   ├── Waiting for Exit and Reading Exit Status
    │   ├── WaitForExitAsync and Cancellation
    │   ├── Cancelling a Wait versus Terminating a Process
    │   ├── Timeouts, Termination, and Child Processes
    │   ├── Process Handles and Disposal
    │   └── Monitoring Limitations and Race Conditions
    │
    ├── 22.07 FILE-SYSTEM API FOUNDATIONS
    │   ├── File, FileInfo, Directory, and DirectoryInfo
    │   ├── Path Construction and Normalization
    │   ├── Absolute and Relative Paths
    │   ├── Temporary Files and Directories
    │   ├── Permissions, Symbolic Links, and Case Sensitivity
    │   └── Detailed File and Stream Operations → File System & Storage Group
    │
    ├── 22.08 FILE-SYSTEM NOTIFICATIONS
    │   ├── FileSystemWatcher
    │   ├── Created, Changed, Deleted, and Renamed Events
    │   ├── Filters and Subdirectory Monitoring
    │   ├── Duplicate Events and Incomplete File Writes
    │   ├── Buffer Overflow and Missed Events
    │   └── Debouncing, Rescanning, and Recovery
    │
    ├── 22.09 TIMERS AND PERIODIC WORK
    │   ├── System.Threading.Timer
    │   ├── System.Timers.Timer
    │   ├── PeriodicTimer
    │   ├── Callback-Based versus Awaitable Timer Models
    │   ├── Overlapping Work, Drift, and Missed Intervals
    │   ├── Cancellation, Disposal, and Shutdown
    │   └── UI Timers versus Background Timers
    │
    ├── 22.10 OS AND RUNTIME INFORMATION
    │   ├── OperatingSystem Platform Checks
    │   ├── RuntimeInformation
    │   ├── OS Architecture versus Process Architecture
    │   ├── Runtime and Framework Descriptions
    │   ├── Platform Compatibility Attributes and Analyzers
    │   └── Capability Checks versus Assumptions Based on OS Names
    │
    └── 22.11 PRACTICAL SYSTEM INTEGRATION
        ├── Build a Cross-Platform Environment Inspection Tool
        ├── Launch a Process and Capture Its Output Safely
        ├── Handle Exit Failures, Cancellation, and Timeouts
        ├── Monitor a Directory with Recovery from Missed Events
        ├── Schedule Periodic Work without Uncontrolled Overlap
        └── Test Permissions, Paths, Cleanup, and Platform Differences