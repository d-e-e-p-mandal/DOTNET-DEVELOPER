🟧 GROUP 09 — SERIALIZATION & DATA FORMATS
│   │
│   ├── 36. JSON
│   │   │
│   │   ├── 36.01 JSON FOUNDATIONS
│   │   │   ├── JSON Syntax
│   │   │   ├── Objects
│   │   │   ├── Arrays
│   │   │   ├── Primitive Values
│   │   │   └── JSON Data Model
│   │   │
│   │   ├── 36.02 JSON VALUE TYPES
│   │   │   ├── String
│   │   │   ├── Number
│   │   │   ├── Boolean
│   │   │   ├── Null
│   │   │   └── Object / Array
│   │   │
│   │   ├── 36.03 JSON SERIALIZATION FUNDAMENTALS
│   │   │   ├── Object-to-JSON Conversion
│   │   │   ├── Property Mapping
│   │   │   ├── Type Conversion
│   │   │   ├── JSON Encoding
│   │   │   └── Serialization Contracts
│   │   │
│   │   ├── 36.04 JSON DESERIALIZATION FUNDAMENTALS
│   │   │   ├── JSON-to-Object Conversion
│   │   │   ├── Object Construction
│   │   │   ├── Property Binding
│   │   │   ├── Type Conversion
│   │   │   └── Deserialization Failures
│   │   │
│   │   ├── 36.05 SYSTEM.TEXT.JSON
│   │   │   ├── JsonSerializer
│   │   │   ├── JsonSerializerOptions
│   │   │   ├── JsonDocument
│   │   │   ├── JsonNode
│   │   │   └── UTF-8 JSON APIs
│   │   │
│   │   ├── 36.06 JSONSERIALIZER
│   │   │   ├── Serialize
│   │   │   ├── Deserialize
│   │   │   ├── Generic APIs
│   │   │   ├── Runtime Type APIs
│   │   │   └── Stream APIs
│   │   │
│   │   ├── 36.07 JSONSERIALIZEROPTIONS
│   │   │   ├── Naming Policies
│   │   │   ├── Ignore Policies
│   │   │   ├── Number Handling
│   │   │   ├── Converter Registration
│   │   │   └── Contract Configuration
│   │   │
│   │   ├── 36.08 PROPERTY NAMING
│   │   │   ├── PropertyNamingPolicy
│   │   │   ├── Camel Case
│   │   │   ├── DictionaryKeyPolicy
│   │   │   ├── JsonPropertyName
│   │   │   └── Naming Contracts
│   │   │
│   │   ├── 36.09 PROPERTY INCLUSION AND IGNORING
│   │   │   ├── Public Properties
│   │   │   ├── Field Inclusion
│   │   │   ├── JsonInclude
│   │   │   ├── JsonIgnore
│   │   │   └── DefaultIgnoreCondition
│   │   │
│   │   ├── 36.10 JSON CONSTRUCTOR BINDING
│   │   │   ├── Default Constructors
│   │   │   ├── Parameterized Constructors
│   │   │   ├── JsonConstructor
│   │   │   ├── Parameter Matching
│   │   │   └── Immutable Objects
│   │   │
│   │   ├── 36.11 JSON COLLECTIONS
│   │   │   ├── Arrays
│   │   │   ├── Lists
│   │   │   ├── Dictionaries
│   │   │   ├── Sets
│   │   │   └── Nested Collections
│   │   │
│   │   ├── 36.12 JSON ENUMS
│   │   │   ├── Numeric Enums
│   │   │   ├── String Enums
│   │   │   ├── JsonStringEnumConverter
│   │   │   ├── Enum Naming
│   │   │   └── Unknown Values
│   │   │
│   │   ├── 36.13 JSON DATE AND TIME
│   │   │   ├── DateTime
│   │   │   ├── DateTimeOffset
│   │   │   ├── DateOnly
│   │   │   ├── TimeOnly
│   │   │   └── ISO 8601
│   │   │
│   │   ├── 36.14 JSON NUMBERS
│   │   │   ├── Integer Values
│   │   │   ├── Floating-Point Values
│   │   │   ├── Decimal Values
│   │   │   ├── Numeric Strings
│   │   │   └── JsonNumberHandling
│   │   │
│   │   ├── 36.15 JSON NULL HANDLING
│   │   │   ├── JSON null
│   │   │   ├── Nullable Reference Types
│   │   │   ├── Nullable Value Types
│   │   │   ├── Null Properties
│   │   │   └── Null Ignore Policies
│   │   │
│   │   ├── 36.16 JSON REFERENCE HANDLING
│   │   │   ├── Object Graphs
│   │   │   ├── Reference Cycles
│   │   │   ├── ReferenceHandler.Preserve
│   │   │   ├── IgnoreCycles
│   │   │   └── Reference Metadata
│   │   │
│   │   ├── 36.17 JSON POLYMORPHISM
│   │   │   ├── Base Types
│   │   │   ├── Derived Types
│   │   │   ├── Type Discriminators
│   │   │   ├── JsonDerivedType
│   │   │   └── Polymorphic Contracts
│   │   │
│   │   ├── 36.18 JSON SERIALIZATION ATTRIBUTES
│   │   │   ├── JsonPropertyName
│   │   │   ├── JsonIgnore
│   │   │   ├── JsonInclude
│   │   │   ├── JsonConstructor
│   │   │   └── JsonConverter
│   │   │
│   │   ├── 36.19 CUSTOM JSON CONVERTERS
│   │   │   ├── JsonConverter<T>
│   │   │   ├── Read
│   │   │   ├── Write
│   │   │   ├── Converter Registration
│   │   │   └── Converter Precedence
│   │   │
│   │   ├── 36.20 JSON CONVERTER FACTORIES
│   │   │   ├── JsonConverterFactory
│   │   │   ├── CanConvert
│   │   │   ├── CreateConverter
│   │   │   ├── Generic Types
│   │   │   └── Runtime Converter Creation
│   │   │
│   │   ├── 36.21 JSONDOCUMENT
│   │   │   ├── Parse
│   │   │   ├── RootElement
│   │   │   ├── JsonElement
│   │   │   ├── Property Navigation
│   │   │   └── Document Lifetime
│   │   │
│   │   ├── 36.22 JSONELEMENT
│   │   │   ├── ValueKind
│   │   │   ├── GetProperty
│   │   │   ├── TryGetProperty
│   │   │   ├── EnumerateObject
│   │   │   └── EnumerateArray
│   │   │
│   │   ├── 36.23 JSONNODE
│   │   │   ├── JsonNode
│   │   │   ├── JsonObject
│   │   │   ├── JsonArray
│   │   │   ├── JsonValue
│   │   │   └── Mutable DOM
│   │   │
│   │   ├── 36.24 JSONNODE MANIPULATION
│   │   │   ├── Property Addition
│   │   │   ├── Property Removal
│   │   │   ├── Array Mutation
│   │   │   ├── Node Replacement
│   │   │   └── Deep Cloning
│   │   │
│   │   ├── 36.25 JSON PATH NAVIGATION
│   │   │   ├── Object Navigation
│   │   │   ├── Array Navigation
│   │   │   ├── Property Lookup
│   │   │   ├── Missing Values
│   │   │   └── Dynamic Structures
│   │   │
│   │   ├── 36.26 UTF8JSONREADER
│   │   │   ├── Forward-Only Parsing
│   │   │   ├── JsonTokenType
│   │   │   ├── Token Values
│   │   │   ├── ReadOnlySpan<byte>
│   │   │   └── Low-Allocation Parsing
│   │   │
│   │   ├── 36.27 UTF8JSONWRITER
│   │   │   ├── Object Writing
│   │   │   ├── Array Writing
│   │   │   ├── Property Writing
│   │   │   ├── Primitive Values
│   │   │   └── UTF-8 Output
│   │   │
│   │   ├── 36.28 STREAMING JSON
│   │   │   ├── Stream Input
│   │   │   ├── Stream Output
│   │   │   ├── Incremental Parsing
│   │   │   ├── Large Payloads
│   │   │   └── Memory Efficiency
│   │   │
│   │   ├── 36.29 ASYNC JSON
│   │   │   ├── SerializeAsync
│   │   │   ├── DeserializeAsync
│   │   │   ├── DeserializeAsyncEnumerable
│   │   │   ├── Cancellation
│   │   │   └── Async Streams
│   │   │
│   │   ├── 36.30 JSON SOURCE GENERATION
│   │   │   ├── JsonSerializerContext
│   │   │   ├── JsonSerializable
│   │   │   ├── Generated Metadata
│   │   │   ├── Reflection Reduction
│   │   │   └── Native AOT Compatibility
│   │   │
│   │   ├── 36.31 JSON SOURCE GENERATION MODES
│   │   │   ├── Metadata Mode
│   │   │   ├── Serialization Optimization
│   │   │   ├── Generated Contracts
│   │   │   ├── Runtime Behavior
│   │   │   └── Performance Trade-Offs
│   │   │
│   │   ├── 36.32 JSONTYPEINFO
│   │   │   ├── JsonTypeInfo
│   │   │   ├── JsonPropertyInfo
│   │   │   ├── Type Metadata
│   │   │   ├── Object Creation
│   │   │   └── Serialization Contracts
│   │   │
│   │   ├── 36.33 CONTRACT CUSTOMIZATION
│   │   │   ├── IJsonTypeInfoResolver
│   │   │   ├── DefaultJsonTypeInfoResolver
│   │   │   ├── Modifiers
│   │   │   ├── Property Metadata
│   │   │   └── Contract Policies
│   │   │
│   │   ├── 36.34 JSON ERROR HANDLING
│   │   │   ├── JsonException
│   │   │   ├── Invalid Syntax
│   │   │   ├── Type Mismatches
│   │   │   ├── JSON Path
│   │   │   └── Line / Byte Position
│   │   │
│   │   ├── 36.35 JSON VALIDATION
│   │   │   ├── Syntax Validation
│   │   │   ├── Structural Validation
│   │   │   ├── Required Properties
│   │   │   ├── Data Constraints
│   │   │   └── Semantic Validation
│   │   │
│   │   ├── 36.36 JSON SCHEMA
│   │   │   ├── Schema Documents
│   │   │   ├── Type Constraints
│   │   │   ├── Object Constraints
│   │   │   ├── Array Constraints
│   │   │   └── Schema Validation
│   │   │
│   │   ├── 36.37 JSON ENCODING
│   │   │   ├── UTF-8
│   │   │   ├── Unicode
│   │   │   ├── Character Escaping
│   │   │   ├── JavaScriptEncoder
│   │   │   └── Encoder Configuration
│   │   │
│   │   ├── 36.38 JSON DEPTH AND SIZE CONTROL
│   │   │   ├── MaxDepth
│   │   │   ├── Payload Size
│   │   │   ├── Nested Structures
│   │   │   ├── Buffer Limits
│   │   │   └── Resource Protection
│   │   │
│   │   ├── 36.39 JSON SECURITY
│   │   │   ├── Untrusted Input
│   │   │   ├── Resource Exhaustion
│   │   │   ├── Unsafe Polymorphism
│   │   │   ├── Sensitive Data Exposure
│   │   │   └── Input Boundaries
│   │   │
│   │   ├── 36.40 JSON PERFORMANCE
│   │   │   ├── UTF-8 Processing
│   │   │   ├── Allocation Reduction
│   │   │   ├── Streaming
│   │   │   ├── Source Generation
│   │   │   └── Buffer Reuse
│   │   │
│   │   ├── 36.41 JSON CONTRACT EVOLUTION
│   │   │   ├── Added Properties
│   │   │   ├── Removed Properties
│   │   │   ├── Renamed Properties
│   │   │   ├── Type Changes
│   │   │   └── Compatibility Strategy
│   │   │
│   │   ├── 36.42 NEWTONSOFT.JSON
│   │   │   ├── JsonConvert
│   │   │   ├── JsonSerializerSettings
│   │   │   ├── JObject / JArray
│   │   │   ├── JsonConverter
│   │   │   └── ContractResolver
│   │   │
│   │   ├── 36.43 SYSTEM.TEXT.JSON VS NEWTONSOFT.JSON
│   │   │   ├── API Model
│   │   │   ├── Feature Differences
│   │   │   ├── Performance
│   │   │   ├── Compatibility
│   │   │   └── Migration Considerations
│   │   │
│   │   ├── 36.44 JSON TESTING
│   │   │   ├── Round-Trip Tests
│   │   │   ├── Contract Tests
│   │   │   ├── Golden Payloads
│   │   │   ├── Invalid Payload Tests
│   │   │   └── Compatibility Tests
│   │   │
│   │   └── 36.45 JSON ENGINEERING PRACTICES
│   │       ├── Keep Contracts Explicit
│   │       ├── Stream Large Payloads
│   │       ├── Validate Untrusted Data
│   │       ├── Design for Contract Evolution
│   │       └── Measure Serialization Performance
│   │
│   ├── 37. XML
│   │   │
│   │   ├── 37.01 XML FOUNDATIONS
│   │   │   ├── XML Documents
│   │   │   ├── Elements
│   │   │   ├── Attributes
│   │   │   ├── Text Content
│   │   │   └── Hierarchical Structure
│   │   │
│   │   ├── 37.02 XML DOCUMENT STRUCTURE
│   │   │   ├── XML Declaration
│   │   │   ├── Root Element
│   │   │   ├── Child Elements
│   │   │   ├── Comments
│   │   │   └── Processing Instructions
│   │   │
│   │   ├── 37.03 WELL-FORMED XML
│   │   │   ├── Matching Tags
│   │   │   ├── Single Root
│   │   │   ├── Attribute Syntax
│   │   │   ├── Escaping
│   │   │   └── Case Sensitivity
│   │   │
│   │   ├── 37.04 XML NAMESPACES
│   │   │   ├── Namespace URIs
│   │   │   ├── Prefixes
│   │   │   ├── Default Namespace
│   │   │   ├── Qualified Names
│   │   │   └── Namespace Resolution
│   │   │
│   │   ├── 37.05 XML ENCODING
│   │   │   ├── UTF-8
│   │   │   ├── UTF-16
│   │   │   ├── XML Declaration
│   │   │   ├── Character References
│   │   │   └── Encoding Detection
│   │   │
│   │   ├── 37.06 XMLDOCUMENT
│   │   │   ├── XmlDocument
│   │   │   ├── Load / LoadXml
│   │   │   ├── DocumentElement
│   │   │   ├── XmlNode
│   │   │   └── Save
│   │   │
│   │   ├── 37.07 XMLNODE
│   │   │   ├── ParentNode
│   │   │   ├── ChildNodes
│   │   │   ├── Attributes
│   │   │   ├── InnerText
│   │   │   └── InnerXml
│   │   │
│   │   ├── 37.08 XML DOM MANIPULATION
│   │   │   ├── CreateElement
│   │   │   ├── CreateAttribute
│   │   │   ├── AppendChild
│   │   │   ├── RemoveChild
│   │   │   └── ReplaceChild
│   │   │
│   │   ├── 37.09 XMLREADER
│   │   │   ├── Forward-Only Reading
│   │   │   ├── NodeType
│   │   │   ├── Read
│   │   │   ├── Attribute Access
│   │   │   └── Value Reading
│   │   │
│   │   ├── 37.10 XMLREADERSETTINGS
│   │   │   ├── Validation
│   │   │   ├── DTD Processing
│   │   │   ├── XmlResolver
│   │   │   ├── Character Checking
│   │   │   └── Input Controls
│   │   │
│   │   ├── 37.11 XMLWRITER
│   │   │   ├── WriteStartElement
│   │   │   ├── WriteAttributeString
│   │   │   ├── WriteString
│   │   │   ├── WriteEndElement
│   │   │   └── Flush
│   │   │
│   │   ├── 37.12 XMLWRITERSETTINGS
│   │   │   ├── Encoding
│   │   │   ├── Indentation
│   │   │   ├── NewLineHandling
│   │   │   ├── OmitXmlDeclaration
│   │   │   └── ConformanceLevel
│   │   │
│   │   ├── 37.13 STREAMING XML
│   │   │   ├── Sequential Processing
│   │   │   ├── Low Memory Usage
│   │   │   ├── Large Documents
│   │   │   ├── Stream Input
│   │   │   └── Stream Output
│   │   │
│   │   ├── 37.14 ASYNCHRONOUS XML
│   │   │   ├── Async XmlReader
│   │   │   ├── Async XmlWriter
│   │   │   ├── Stream I/O
│   │   │   ├── Async Parsing
│   │   │   └── Async Writing
│   │   │
│   │   ├── 37.15 LINQ TO XML
│   │   │   ├── XDocument
│   │   │   ├── XElement
│   │   │   ├── XAttribute
│   │   │   ├── XNode
│   │   │   └── XName
│   │   │
│   │   ├── 37.16 XDOCUMENT
│   │   │   ├── Load
│   │   │   ├── Parse
│   │   │   ├── Root
│   │   │   ├── Declaration
│   │   │   └── Save
│   │   │
│   │   ├── 37.17 XELEMENT
│   │   │   ├── Name
│   │   │   ├── Value
│   │   │   ├── Elements
│   │   │   ├── Attributes
│   │   │   └── Descendants
│   │   │
│   │   ├── 37.18 XNAME AND XNAMESPACE
│   │   │   ├── Expanded Names
│   │   │   ├── Namespace URIs
│   │   │   ├── Qualified Elements
│   │   │   ├── Namespace Operators
│   │   │   └── Namespace-Aware Queries
│   │   │
│   │   ├── 37.19 LINQ TO XML QUERIES
│   │   │   ├── Elements
│   │   │   ├── Descendants
│   │   │   ├── Ancestors
│   │   │   ├── Attributes
│   │   │   └── LINQ Operators
│   │   │
│   │   ├── 37.20 LINQ TO XML TRANSFORMATIONS
│   │   │   ├── Projection
│   │   │   ├── Filtering
│   │   │   ├── Element Construction
│   │   │   ├── Attribute Construction
│   │   │   └── Document Transformation
│   │   │
│   │   ├── 37.21 XMLSERIALIZER
│   │   │   ├── Serialize
│   │   │   ├── Deserialize
│   │   │   ├── Object Mapping
│   │   │   ├── Public Members
│   │   │   └── XML Contracts
│   │   │
│   │   ├── 37.22 XML SERIALIZATION ATTRIBUTES
│   │   │   ├── XmlRoot
│   │   │   ├── XmlElement
│   │   │   ├── XmlAttribute
│   │   │   ├── XmlArray
│   │   │   └── XmlIgnore
│   │   │
│   │   ├── 37.23 XML SERIALIZATION CONTRACTS
│   │   │   ├── Root Mapping
│   │   │   ├── Member Mapping
│   │   │   ├── Collection Mapping
│   │   │   ├── Namespace Mapping
│   │   │   └── Contract Evolution
│   │   │
│   │   ├── 37.24 XPATH FOUNDATIONS
│   │   │   ├── XPath Expressions
│   │   │   ├── Location Paths
│   │   │   ├── Predicates
│   │   │   ├── Functions
│   │   │   └── Node Selection
│   │   │
│   │   ├── 37.25 XPATH AXES
│   │   │   ├── Child
│   │   │   ├── Descendant
│   │   │   ├── Parent
│   │   │   ├── Ancestor
│   │   │   └── Attribute
│   │   │
│   │   ├── 37.26 XPATH IN .NET
│   │   │   ├── XPathDocument
│   │   │   ├── XPathNavigator
│   │   │   ├── Select
│   │   │   ├── Evaluate
│   │   │   └── Namespace Context
│   │   │
│   │   ├── 37.27 XSD FOUNDATIONS
│   │   │   ├── XML Schema
│   │   │   ├── Elements
│   │   │   ├── Attributes
│   │   │   ├── Simple Types
│   │   │   └── Complex Types
│   │   │
│   │   ├── 37.28 XSD TYPE SYSTEM
│   │   │   ├── Built-In Types
│   │   │   ├── Restrictions
│   │   │   ├── Enumerations
│   │   │   ├── Complex Content
│   │   │   └── Type Extension
│   │   │
│   │   ├── 37.29 XSD STRUCTURAL CONSTRAINTS
│   │   │   ├── Sequence
│   │   │   ├── Choice
│   │   │   ├── Cardinality
│   │   │   ├── Required Attributes
│   │   │   └── Element Constraints
│   │   │
│   │   ├── 37.30 XSD VALIDATION
│   │   │   ├── XmlSchemaSet
│   │   │   ├── ValidationType
│   │   │   ├── Validation Events
│   │   │   ├── Schema Errors
│   │   │   └── Schema Warnings
│   │   │
│   │   ├── 37.31 XSLT FOUNDATIONS
│   │   │   ├── Stylesheets
│   │   │   ├── Templates
│   │   │   ├── Match Patterns
│   │   │   ├── XPath Expressions
│   │   │   └── Output Documents
│   │   │
│   │   ├── 37.32 XSLT IN .NET
│   │   │   ├── XslCompiledTransform
│   │   │   ├── Load
│   │   │   ├── Transform
│   │   │   ├── XsltArgumentList
│   │   │   └── Output Settings
│   │   │
│   │   ├── 37.33 XML NAMESPACE MANAGEMENT
│   │   │   ├── XmlNamespaceManager
│   │   │   ├── Prefix Registration
│   │   │   ├── Namespace Lookup
│   │   │   ├── XPath Integration
│   │   │   └── Qualified Selection
│   │   │
│   │   ├── 37.34 XML WHITESPACE
│   │   │   ├── Significant Whitespace
│   │   │   ├── Insignificant Whitespace
│   │   │   ├── PreserveWhitespace
│   │   │   ├── Formatting
│   │   │   └── Normalization
│   │   │
│   │   ├── 37.35 XML CANONICALIZATION CONCEPTS
│   │   │   ├── Stable Representation
│   │   │   ├── Namespace Normalization
│   │   │   ├── Attribute Ordering
│   │   │   ├── Whitespace Handling
│   │   │   └── Signature Scenarios
│   │   │
│   │   ├── 37.36 XML ERROR HANDLING
│   │   │   ├── XmlException
│   │   │   ├── Malformed Documents
│   │   │   ├── Validation Failures
│   │   │   ├── Line Information
│   │   │   └── Error Reporting
│   │   │
│   │   ├── 37.37 XML SECURITY
│   │   │   ├── Untrusted XML
│   │   │   ├── DTD Processing
│   │   │   ├── External Entities
│   │   │   ├── XmlResolver
│   │   │   └── Entity Expansion
│   │   │
│   │   ├── 37.38 XML RESOURCE LIMITS
│   │   │   ├── Document Size
│   │   │   ├── Maximum Characters
│   │   │   ├── Entity Limits
│   │   │   ├── Memory Consumption
│   │   │   └── Parser Boundaries
│   │   │
│   │   ├── 37.39 XML PERFORMANCE
│   │   │   ├── DOM Memory Cost
│   │   │   ├── Streaming Readers
│   │   │   ├── Streaming Writers
│   │   │   ├── Query Cost
│   │   │   └── Large Document Processing
│   │   │
│   │   ├── 37.40 XML CONTRACT EVOLUTION
│   │   │   ├── Added Elements
│   │   │   ├── Optional Elements
│   │   │   ├── Namespace Versions
│   │   │   ├── Schema Evolution
│   │   │   └── Compatibility
│   │   │
│   │   ├── 37.41 XML INTEROPERABILITY
│   │   │   ├── Legacy Systems
│   │   │   ├── SOAP Documents
│   │   │   ├── Business Documents
│   │   │   ├── Industry Schemas
│   │   │   └── Cross-Platform Exchange
│   │   │
│   │   ├── 37.42 XML TESTING
│   │   │   ├── Round-Trip Tests
│   │   │   ├── Schema Validation Tests
│   │   │   ├── Namespace Tests
│   │   │   ├── Malformed XML Tests
│   │   │   └── Transformation Tests
│   │   │
│   │   └── 37.43 XML ENGINEERING PRACTICES
│   │       ├── Use Streaming for Large Documents
│   │       ├── Handle Namespaces Explicitly
│   │       ├── Validate External Contracts
│   │       ├── Disable Unsafe External Resolution
│   │       └── Version Schemas Deliberately
│   │
│   ├── 38. BINARY SERIALIZATION
│   │   │
│   │   ├── 38.01 BINARY DATA FOUNDATIONS
│   │   │   ├── Bits and Bytes
│   │   │   ├── Binary Representation
│   │   │   ├── Byte Sequences
│   │   │   ├── Data Layout
│   │   │   └── Binary Protocols
│   │   │
│   │   ├── 38.02 BINARY SERIALIZATION FUNDAMENTALS
│   │   │   ├── Object Encoding
│   │   │   ├── Object Decoding
│   │   │   ├── Binary Contracts
│   │   │   ├── Payload Layout
│   │   │   └── Type Representation
│   │   │
│   │   ├── 38.03 TEXT VS BINARY SERIALIZATION
│   │   │   ├── Human Readability
│   │   │   ├── Payload Size
│   │   │   ├── Processing Cost
│   │   │   ├── Schema Requirements
│   │   │   └── Interoperability
│   │   │
│   │   ├── 38.04 BINARYREADER
│   │   │   ├── Primitive Reads
│   │   │   ├── String Reads
│   │   │   ├── Byte Reads
│   │   │   ├── Stream Position
│   │   │   └── Disposal
│   │   │
│   │   ├── 38.05 BINARYWRITER
│   │   │   ├── Primitive Writes
│   │   │   ├── String Writes
│   │   │   ├── Byte Writes
│   │   │   ├── Stream Output
│   │   │   └── Flush
│   │   │
│   │   ├── 38.06 BINARY DATA LAYOUT
│   │   │   ├── Headers
│   │   │   ├── Fields
│   │   │   ├── Offsets
│   │   │   ├── Length Prefixes
│   │   │   └── Payload Boundaries
│   │   │
│   │   ├── 38.07 ENDIANNESS
│   │   │   ├── Little Endian
│   │   │   ├── Big Endian
│   │   │   ├── Byte Ordering
│   │   │   ├── Conversion
│   │   │   └── Cross-Platform Formats
│   │   │
│   │   ├── 38.08 BINARYPRIMITIVES
│   │   │   ├── Primitive Reading
│   │   │   ├── Primitive Writing
│   │   │   ├── Endian Conversion
│   │   │   ├── Span-Based APIs
│   │   │   └── Low-Level Encoding
│   │   │
│   │   ├── 38.09 LENGTH-PREFIXED DATA
│   │   │   ├── Length Headers
│   │   │   ├── Payload Boundaries
│   │   │   ├── Variable-Length Data
│   │   │   ├── Bounds Checking
│   │   │   └── Stream Parsing
│   │   │
│   │   ├── 38.10 VARIABLE-LENGTH INTEGER ENCODING
│   │   │   ├── Varints
│   │   │   ├── Compact Integers
│   │   │   ├── Zigzag Concepts
│   │   │   ├── Encoding Size
│   │   │   └── Protocol Usage
│   │   │
│   │   ├── 38.11 BINARY FORMAT VERSIONING
│   │   │   ├── Format Versions
│   │   │   ├── Optional Fields
│   │   │   ├── Field Addition
│   │   │   ├── Field Removal
│   │   │   └── Compatibility
│   │   │
│   │   ├── 38.12 MEMORYPACK
│   │   │   ├── MemoryPackable Types
│   │   │   ├── Serialization
│   │   │   ├── Deserialization
│   │   │   ├── Generated Code
│   │   │   └── Binary Payloads
│   │   │
│   │   ├── 38.13 MEMORYPACK CODE GENERATION
│   │   │   ├── Compile-Time Generation
│   │   │   ├── Generated Formatters
│   │   │   ├── Type Metadata
│   │   │   ├── Partial Types
│   │   │   └── Runtime Efficiency
│   │   │
│   │   ├── 38.14 MEMORYPACK CONTRACTS
│   │   │   ├── Serializable Members
│   │   │   ├── Member Ordering
│   │   │   ├── Ignore Rules
│   │   │   ├── Constructors
│   │   │   └── Version Tolerance
│   │   │
│   │   ├── 38.15 MESSAGEPACK FOUNDATIONS
│   │   │   ├── MessagePack Format
│   │   │   ├── Compact Binary Values
│   │   │   ├── Arrays
│   │   │   ├── Maps
│   │   │   └── Extension Types
│   │   │
│   │   ├── 38.16 MESSAGEPACK FOR C#
│   │   │   ├── Serializer
│   │   │   ├── Deserializer
│   │   │   ├── Attributes
│   │   │   ├── Formatters
│   │   │   └── Resolvers
│   │   │
│   │   ├── 38.17 MESSAGEPACK CONTRACTS
│   │   │   ├── MessagePackObject
│   │   │   ├── Key
│   │   │   ├── Indexed Keys
│   │   │   ├── String Keys
│   │   │   └── Contract Evolution
│   │   │
│   │   ├── 38.18 MESSAGEPACK FORMATTERS
│   │   │   ├── Custom Formatters
│   │   │   ├── Serialize
│   │   │   ├── Deserialize
│   │   │   ├── Custom Types
│   │   │   └── Formatter Registration
│   │   │
│   │   ├── 38.19 MESSAGEPACK RESOLVERS
│   │   │   ├── Resolver Model
│   │   │   ├── Formatter Lookup
│   │   │   ├── Composite Resolvers
│   │   │   ├── Generated Resolvers
│   │   │   └── Resolver Configuration
│   │   │
│   │   ├── 38.20 PROTOCOL BUFFERS FOUNDATIONS
│   │   │   ├── Schema-Driven Serialization
│   │   │   ├── .proto Files
│   │   │   ├── Messages
│   │   │   ├── Fields
│   │   │   └── Binary Wire Format
│   │   │
│   │   ├── 38.21 PROTOBUF SCALAR TYPES
│   │   │   ├── Integer Types
│   │   │   ├── Floating-Point Types
│   │   │   ├── Boolean
│   │   │   ├── String
│   │   │   └── Bytes
│   │   │
│   │   ├── 38.22 PROTOBUF MESSAGE TYPES
│   │   │   ├── Nested Messages
│   │   │   ├── Repeated Fields
│   │   │   ├── Maps
│   │   │   ├── Enums
│   │   │   └── oneof
│   │   │
│   │   ├── 38.23 PROTOBUF FIELD NUMBERS
│   │   │   ├── Field Tags
│   │   │   ├── Wire Identity
│   │   │   ├── Stable Numbers
│   │   │   ├── Reserved Numbers
│   │   │   └── Compatibility
│   │   │
│   │   ├── 38.24 PROTOBUF WIRE TYPES
│   │   │   ├── Varint
│   │   │   ├── Fixed32
│   │   │   ├── Fixed64
│   │   │   ├── Length-Delimited
│   │   │   └── Field Keys
│   │   │
│   │   ├── 38.25 PROTOBUF CODE GENERATION
│   │   │   ├── .proto Input
│   │   │   ├── protoc
│   │   │   ├── Generated C# Types
│   │   │   ├── Parser APIs
│   │   │   └── Build Integration
│   │   │
│   │   ├── 38.26 PROTOBUF SERIALIZATION
│   │   │   ├── Message Encoding
│   │   │   ├── Message Parsing
│   │   │   ├── CodedInputStream
│   │   │   ├── CodedOutputStream
│   │   │   └── ByteString
│   │   │
│   │   ├── 38.27 PROTOBUF VERSIONING
│   │   │   ├── Adding Fields
│   │   │   ├── Removing Fields
│   │   │   ├── Reserved Fields
│   │   │   ├── Unknown Fields
│   │   │   └── Compatibility Rules
│   │   │
│   │   ├── 38.28 SCHEMA EVOLUTION
│   │   │   ├── Backward Compatibility
│   │   │   ├── Forward Compatibility
│   │   │   ├── Optional Data
│   │   │   ├── Field Stability
│   │   │   └── Migration Strategy
│   │   │
│   │   ├── 38.29 SPAN-BASED BINARY PROCESSING
│   │   │   ├── Span<byte>
│   │   │   ├── ReadOnlySpan<byte>
│   │   │   ├── Slicing
│   │   │   ├── Primitive Access
│   │   │   └── Allocation Avoidance
│   │   │
│   │   ├── 38.30 MEMORY-BASED BINARY PROCESSING
│   │   │   ├── Memory<byte>
│   │   │   ├── ReadOnlyMemory<byte>
│   │   │   ├── Async Compatibility
│   │   │   ├── Buffer Ownership
│   │   │   └── Memory Lifetime
│   │   │
│   │   ├── 38.31 BUFFER MANAGEMENT
│   │   │   ├── byte[]
│   │   │   ├── ArrayPool<byte>
│   │   │   ├── Pooled Buffers
│   │   │   ├── Buffer Reuse
│   │   │   └── Buffer Lifetime
│   │   │
│   │   ├── 38.32 BINARY STREAMING
│   │   │   ├── Partial Reads
│   │   │   ├── Partial Writes
│   │   │   ├── Message Framing
│   │   │   ├── Buffering
│   │   │   └── Incremental Parsing
│   │   │
│   │   ├── 38.33 ZERO-COPY SERIALIZATION CONCEPTS
│   │   │   ├── Buffer Slicing
│   │   │   ├── Memory Views
│   │   │   ├── Copy Avoidance
│   │   │   ├── Ownership
│   │   │   └── Lifetime Safety
│   │   │
│   │   ├── 38.34 BINARY SERIALIZATION PERFORMANCE
│   │   │   ├── Payload Size
│   │   │   ├── Serialization Throughput
│   │   │   ├── Deserialization Throughput
│   │   │   ├── Allocations
│   │   │   └── Memory Consumption
│   │   │
│   │   ├── 38.35 BINARY SERIALIZATION SECURITY
│   │   │   ├── Untrusted Payloads
│   │   │   ├── Length Validation
│   │   │   ├── Resource Limits
│   │   │   ├── Malformed Data
│   │   │   └── Type Safety
│   │   │
│   │   ├── 38.36 LEGACY BINARYFORMATTER
│   │   │   ├── BinaryFormatter History
│   │   │   ├── Object Graph Serialization
│   │   │   ├── Unsafe Deserialization
│   │   │   ├── Legacy Compatibility
│   │   │   └── Migration Away
│   │   │
│   │   ├── 38.37 BINARY FORMAT SELECTION
│   │   │   ├── Schema Requirements
│   │   │   ├── Cross-Language Support
│   │   │   ├── Payload Size
│   │   │   ├── Performance
│   │   │   └── Versioning
│   │   │
│   │   ├── 38.38 BINARY SERIALIZATION TESTING
│   │   │   ├── Round-Trip Tests
│   │   │   ├── Golden Binary Payloads
│   │   │   ├── Compatibility Tests
│   │   │   ├── Malformed Payload Tests
│   │   │   └── Performance Tests
│   │   │
│   │   └── 38.39 BINARY SERIALIZATION PRACTICES
│   │       ├── Treat Binary Layouts as Contracts
│   │       ├── Validate Lengths Before Allocation
│   │       ├── Plan Schema Evolution
│   │       ├── Avoid Unsafe Object Deserialization
│   │       └── Benchmark Representative Payloads
│   │
│   └── 39. OTHER FORMATS
│       │
│       ├── 39.01 DATA FORMAT SELECTION
│       │   ├── Human Readability
│       │   ├── Machine Efficiency
│       │   ├── Schema Support
│       │   ├── Interoperability
│       │   └── Ecosystem Support
│       │
│       ├── 39.02 CSV FOUNDATIONS
│       │   ├── Records
│       │   ├── Fields
│       │   ├── Delimiters
│       │   ├── Headers
│       │   └── Line Endings
│       │
│       ├── 39.03 CSV ESCAPING
│       │   ├── Quoted Fields
│       │   ├── Embedded Delimiters
│       │   ├── Embedded Quotes
│       │   ├── Embedded Newlines
│       │   └── Empty Fields
│       │
│       ├── 39.04 CSV READING
│       │   ├── Record Parsing
│       │   ├── Header Reading
│       │   ├── Field Access
│       │   ├── Type Conversion
│       │   └── Error Handling
│       │
│       ├── 39.05 CSV WRITING
│       │   ├── Header Output
│       │   ├── Record Output
│       │   ├── Field Formatting
│       │   ├── Escaping
│       │   └── Stream Writing
│       │
│       ├── 39.06 CSVHELPER
│       │   ├── CsvReader
│       │   ├── CsvWriter
│       │   ├── Class Mapping
│       │   ├── Type Conversion
│       │   └── Configuration
│       │
│       ├── 39.07 CSV CLASS MAPPING
│       │   ├── Property Mapping
│       │   ├── Column Names
│       │   ├── Column Indexes
│       │   ├── Custom Converters
│       │   └── Optional Fields
│       │
│       ├── 39.08 CSV CULTURE AND FORMATTING
│       │   ├── CultureInfo
│       │   ├── Number Formats
│       │   ├── Date Formats
│       │   ├── Delimiter Differences
│       │   └── Locale Compatibility
│       │
│       ├── 39.09 LARGE CSV PROCESSING
│       │   ├── Streaming
│       │   ├── Row-by-Row Processing
│       │   ├── Async I/O
│       │   ├── Batch Processing
│       │   └── Memory Control
│       │
│       ├── 39.10 CSV SECURITY
│       │   ├── Formula Injection
│       │   ├── Malformed Records
│       │   ├── Untrusted Fields
│       │   ├── Resource Limits
│       │   └── Output Sanitization
│       │
│       ├── 39.11 YAML FOUNDATIONS
│       │   ├── Scalars
│       │   ├── Sequences
│       │   ├── Mappings
│       │   ├── Indentation
│       │   └── Documents
│       │
│       ├── 39.12 YAML SCALARS
│       │   ├── Strings
│       │   ├── Numbers
│       │   ├── Booleans
│       │   ├── Null
│       │   └── Block Scalars
│       │
│       ├── 39.13 YAML COLLECTIONS
│       │   ├── Block Sequences
│       │   ├── Flow Sequences
│       │   ├── Block Mappings
│       │   ├── Flow Mappings
│       │   └── Nested Collections
│       │
│       ├── 39.14 YAML ADVANCED FEATURES
│       │   ├── Anchors
│       │   ├── Aliases
│       │   ├── Tags
│       │   ├── Multi-Line Scalars
│       │   └── Multiple Documents
│       │
│       ├── 39.15 YAML IN .NET
│       │   ├── YamlDotNet
│       │   ├── Serializer
│       │   ├── Deserializer
│       │   ├── Object Mapping
│       │   └── Naming Conventions
│       │
│       ├── 39.16 YAML SECURITY
│       │   ├── Untrusted YAML
│       │   ├── Type Resolution
│       │   ├── Alias Expansion
│       │   ├── Resource Exhaustion
│       │   └── Input Validation
│       │
│       ├── 39.17 TOML FOUNDATIONS
│       │   ├── Key-Value Pairs
│       │   ├── Tables
│       │   ├── Arrays
│       │   ├── Primitive Values
│       │   └── Configuration Documents
│       │
│       ├── 39.18 TOML VALUE TYPES
│       │   ├── Strings
│       │   ├── Integers
│       │   ├── Floating-Point Values
│       │   ├── Booleans
│       │   └── Date/Time Values
│       │
│       ├── 39.19 TOML TABLES
│       │   ├── Standard Tables
│       │   ├── Nested Tables
│       │   ├── Arrays of Tables
│       │   ├── Dotted Keys
│       │   └── Inline Tables
│       │
│       ├── 39.20 TOML IN .NET
│       │   ├── TOML Libraries
│       │   ├── Parsing
│       │   ├── Object Mapping
│       │   ├── Serialization
│       │   └── Configuration Scenarios
│       │
│       ├── 39.21 AVRO FOUNDATIONS
│       │   ├── Schema-Driven Data
│       │   ├── Binary Encoding
│       │   ├── Records
│       │   ├── Primitive Types
│       │   └── Complex Types
│       │
│       ├── 39.22 AVRO SCHEMAS
│       │   ├── Record Schemas
│       │   ├── Fields
│       │   ├── Arrays
│       │   ├── Maps
│       │   └── Unions
│       │
│       ├── 39.23 AVRO SERIALIZATION
│       │   ├── Writer Schema
│       │   ├── Reader Schema
│       │   ├── Datum Writing
│       │   ├── Datum Reading
│       │   └── Binary Encoding
│       │
│       ├── 39.24 AVRO OBJECT CONTAINER FILES
│       │   ├── File Header
│       │   ├── Embedded Schema
│       │   ├── Data Blocks
│       │   ├── Compression Codecs
│       │   └── Synchronization Markers
│       │
│       ├── 39.25 AVRO SCHEMA EVOLUTION
│       │   ├── Writer/Reader Resolution
│       │   ├── Added Fields
│       │   ├── Default Values
│       │   ├── Type Promotion
│       │   └── Compatibility
│       │
│       ├── 39.26 AVRO IN .NET
│       │   ├── Avro Libraries
│       │   ├── Generic Records
│       │   ├── Specific Records
│       │   ├── Schema Handling
│       │   └── Stream Integration
│       │
│       ├── 39.27 FORM URL ENCODING
│       │   ├── application/x-www-form-urlencoded
│       │   ├── Name/Value Pairs
│       │   ├── Percent Encoding
│       │   ├── FormUrlEncodedContent
│       │   └── HTTP Form Payloads
│       │
│       ├── 39.28 MULTIPART FUNDAMENTALS
│       │   ├── multipart/form-data
│       │   ├── Boundaries
│       │   ├── Parts
│       │   ├── Part Headers
│       │   └── Part Bodies
│       │
│       ├── 39.29 MULTIPARTFORMDATACONTENT
│       │   ├── MultipartFormDataContent
│       │   ├── StringContent
│       │   ├── StreamContent
│       │   ├── ByteArrayContent
│       │   └── Content-Disposition
│       │
│       ├── 39.30 MULTIPART FILE UPLOADS
│       │   ├── File Names
│       │   ├── Content Types
│       │   ├── File Streams
│       │   ├── Additional Form Fields
│       │   └── Request Construction
│       │
│       ├── 39.31 MULTIPART FILE DOWNLOADS
│       │   ├── Multipart Responses
│       │   ├── Part Identification
│       │   ├── Header Parsing
│       │   ├── Stream Extraction
│       │   └── File Persistence
│       │
│       ├── 39.32 MULTIPART STREAMING
│       │   ├── Large Files
│       │   ├── Streaming Parts
│       │   ├── Buffer Management
│       │   ├── Request Limits
│       │   └── Temporary Storage
│       │
│       ├── 39.33 MIME TYPES
│       │   ├── Media Types
│       │   ├── Content-Type
│       │   ├── Charset
│       │   ├── Binary Media
│       │   └── Structured Media Types
│       │
│       ├── 39.34 CHARACTER ENCODING
│       │   ├── UTF-8
│       │   ├── UTF-16
│       │   ├── ASCII
│       │   ├── BOM
│       │   └── Encoding Conversion
│       │
│       ├── 39.35 CONTENT COMPRESSION
│       │   ├── GZip
│       │   ├── Brotli
│       │   ├── Compression Streams
│       │   ├── Payload Size
│       │   └── CPU Trade-Offs
│       │
│       ├── 39.36 FORMAT DETECTION
│       │   ├── File Extensions
│       │   ├── Media Types
│       │   ├── Magic Bytes
│       │   ├── Content Inspection
│       │   └── Detection Limitations
│       │
│       ├── 39.37 FORMAT CONVERSION
│       │   ├── Source Format
│       │   ├── Intermediate Model
│       │   ├── Target Format
│       │   ├── Type Mapping
│       │   └── Information Loss
│       │
│       ├── 39.38 DATA CONTRACT EVOLUTION
│       │   ├── Field Addition
│       │   ├── Field Removal
│       │   ├── Field Renaming
│       │   ├── Type Changes
│       │   └── Compatibility
│       │
│       ├── 39.39 SERIALIZATION VALIDATION
│       │   ├── Syntax Validation
│       │   ├── Schema Validation
│       │   ├── Structural Validation
│       │   ├── Semantic Validation
│       │   └── Size Validation
│       │
│       ├── 39.40 SERIALIZATION SECURITY
│       │   ├── Untrusted Data
│       │   ├── Unsafe Type Construction
│       │   ├── Resource Exhaustion
│       │   ├── Parser Configuration
│       │   └── Payload Limits
│       │
│       ├── 39.41 SERIALIZATION PERFORMANCE
│       │   ├── Throughput
│       │   ├── Latency
│       │   ├── Payload Size
│       │   ├── Allocations
│       │   └── Streaming Capability
│       │
│       ├── 39.42 SERIALIZATION TESTING
│       │   ├── Round-Trip Tests
│       │   ├── Golden Files
│       │   ├── Compatibility Tests
│       │   ├── Malformed Input Tests
│       │   └── Boundary Tests
│       │
│       ├── 39.43 CROSS-LANGUAGE INTEROPERABILITY
│       │   ├── Type Mapping
│       │   ├── Numeric Precision
│       │   ├── Date/Time Representation
│       │   ├── Character Encoding
│       │   └── Schema Compatibility
│       │
│       ├── 39.44 FORMAT TRADE-OFFS
│       │   ├── JSON vs XML
│       │   ├── Text vs Binary
│       │   ├── Schema vs Schema-Less
│       │   ├── Compactness vs Readability
│       │   └── Flexibility vs Strictness
│       │
│       └── 39.45 DATA FORMAT ENGINEERING PRACTICES
│           ├── Choose Formats from Contract Requirements
│           ├── Treat External Payloads as Untrusted
│           ├── Stream Large Data Sets
│           ├── Design for Schema Evolution
│           └── Test Cross-Version Compatibility