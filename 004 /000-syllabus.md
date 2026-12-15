🟨 GROUP 04 — .NET SDK, CLI & PROJECT SYSTEM
│
├── 15. .NET SDK
│   │
│   ├── 15.01 INTRODUCTION TO THE SDK
│   │   ├── Purpose of the .NET Software Development Kit
│   │   ├── SDK versus Runtime versus Targeting Pack
│   │   ├── CLI, Compilers, MSBuild, Templates, and Development Tools
│   │   ├── SDK Requirements for Building Different Application Types
│   │   └── Development Machine versus Build Agent versus Deployment Server
│   │
│   ├── 15.02 INSTALLATION AND INITIAL SETUP
│   │   ├── Installing on Windows, Linux, and macOS
│   │   ├── Official Installers and Operating-System Package Managers
│   │   ├── Installation Scripts for Automated and CI Environments
│   │   ├── Selecting Processor Architecture
│   │   ├── Installation Directories, PATH, and DOTNET_ROOT
│   │   ├── System-Wide versus User-Local Installation
│   │   └── Verifying SDK and Runtime Availability
│   │
│   ├── 15.03 SDK VERSIONS AND SELECTION
│   │   ├── SDK Versions, Feature Bands, and Servicing Updates
│   │   ├── Listing Installed SDKs and Runtimes
│   │   ├── Side-by-Side SDK Installation
│   │   ├── SDK Discovery and Selection
│   │   ├── global.json and Repository-Level SDK Selection
│   │   ├── Roll-Forward Policies and Prerelease Selection
│   │   └── SDK Selection versus Application Runtime Selection
│   │
│   ├── 15.04 FRAMEWORK AND LANGUAGE COMPATIBILITY
│   │   ├── SDK Version versus Target Framework
│   │   ├── SDK Version versus C# Language Version
│   │   ├── Targeting Older Frameworks with a Newer SDK
│   │   ├── Reference Assemblies and Available APIs
│   │   ├── Preview SDKs and Preview Language Features
│   │   └── Compatibility Errors and Unsupported Targets
│   │
│   ├── 15.05 TARGETING PACKS AND RUNTIME PACKS
│   │   ├── Compile-Time Reference Packs
│   │   ├── Runtime Implementation Packs
│   │   ├── Apphost Packs
│   │   ├── Framework References
│   │   ├── Runtime Identifiers and Platform Assets
│   │   └── Pack Resolution during Restore, Build, and Publish
│   │
│   ├── 15.06 WORKLOADS
│   │   ├── Workloads versus NuGet Packages versus .NET Tools
│   │   ├── Discovering and Installing Workloads
│   │   ├── Listing, Updating, and Repairing Workloads
│   │   ├── Restoring Project Workload Requirements
│   │   ├── Workload Manifests, Packs, and Version Sets
│   │   ├── Mobile, MAUI, and WebAssembly Toolchains
│   │   ├── Platform-Specific Prerequisites
│   │   └── Removing Workloads and Cleaning Unused Components
│   │
│   ├── 15.07 EDITOR AND IDE INTEGRATION
│   │   ├── Visual Studio, VS Code, and Rider
│   │   ├── SDK Discovery by Development Tools
│   │   ├── Language Services and Project Loading
│   │   ├── Debuggers and Launch Profiles
│   │   └── Diagnosing Differences between IDE and Terminal Builds
│   │
│   └── 15.08 SDK MAINTENANCE AND TROUBLESHOOTING
│       ├── Updating and Removing SDK Installations
│       ├── Installation Ownership and Package-Manager Consistency
│       ├── Missing SDK and Architecture-Mismatch Errors
│       ├── Broken PATH and Conflicting Installations
│       ├── Proxy, Certificate, and Offline Installation Issues
│       ├── Workload and Targeting-Pack Resolution Failures
│       └── Reproducible SDK Setup for Teams and CI
│
├── 16. DOTNET CLI
│   │
│   ├── 16.01 CLI FOUNDATIONS
│   │   ├── Command Structure, Arguments, Options, and Subcommands
│   │   ├── Command Help and SDK-Specific Availability
│   │   ├── Working Directory and Project Discovery
│   │   ├── Relative Paths, Absolute Paths, and Shell Quoting
│   │   ├── Exit Codes and Automation
│   │   ├── Verbosity, Terminal Logging, and Diagnostic Output
│   │   └── CLI Options versus Arguments Passed to an Application
│   │
│   ├── 16.02 TEMPLATE DISCOVERY AND MANAGEMENT
│   │   ├── Listing and Searching Project Templates
│   │   ├── Template Short Names and Template Options
│   │   ├── Built-In versus Workload versus Third-Party Templates
│   │   ├── Installing a Specific Template Package Version
│   │   ├── Updating and Uninstalling Template Packages
│   │   ├── Previewing Template Output
│   │   └── Existing Files, Name Conflicts, and Overwrite Behavior
│   │
│   ├── 16.03 PROJECT CREATION
│   │   ├── Project Names, Output Directories, and Root Namespaces
│   │   ├── Choosing C#, F#, or Visual Basic Where Supported
│   │   ├── Selecting a Supported Target Framework
│   │   ├── SDK Version versus Framework Version versus Template Version
│   │   ├── Authentication and Other Template-Specific Options
│   │   ├── Initial Restore and Skipping Restore
│   │   └── Creating Projects within an Existing Repository
│   │
│   ├── 16.04 APPLICATION AND LIBRARY PROJECT TYPES
│   │   ├── Console Applications
│   │   ├── Class Libraries
│   │   ├── Worker Services
│   │   ├── ASP.NET Core Empty Applications
│   │   ├── Web APIs with Controllers or Minimal APIs
│   │   ├── MVC and Razor Pages Applications
│   │   ├── Blazor Applications and Razor Class Libraries
│   │   ├── gRPC Services
│   │   ├── Windows Forms and WPF Applications
│   │   ├── MAUI and Other Workload-Provided Projects
│   │   └── Test Projects and Additional Template Ecosystems
│   │
│   ├── 16.05 SOLUTION MANAGEMENT
│   │   ├── Creating Solutions
│   │   ├── .sln and .slnx Formats
│   │   ├── Adding Existing Projects
│   │   ├── Listing Solution Projects
│   │   ├── Removing Projects from a Solution
│   │   ├── Solution Folders and Repository Organization
│   │   └── Solution Membership versus Project Dependencies
│   │
│   ├── 16.06 PROJECT REFERENCES
│   │   ├── Adding, Listing, and Removing Project References
│   │   ├── Referencing a Class Library from an Application
│   │   ├── Framework Compatibility between Projects
│   │   ├── Dependency Direction and Circular References
│   │   └── Project References versus Package and Assembly References
│   │
│   ├── 16.07 PACKAGE MANAGEMENT
│   │   ├── Adding and Removing NuGet Packages
│   │   ├── Selecting Explicit Package Versions
│   │   ├── Stable and Prerelease Packages
│   │   ├── Listing Direct and Transitive Dependencies
│   │   ├── Finding Outdated, Deprecated, and Vulnerable Packages
│   │   ├── Updating Packages and Reviewing Compatibility
│   │   ├── Package Search and SDK-Specific Package Commands
│   │   └── Detailed Package Governance → NuGet Group
│   │
│   ├── 16.08 DEPENDENCY RESTORE
│   │   ├── Explicit Restore and Implicit Restore
│   │   ├── Project and Solution Restore
│   │   ├── Package Sources and Authenticated Feeds
│   │   ├── Package Caches and Restore Assets
│   │   ├── Lock Files and Locked Restore
│   │   ├── Runtime-Specific Restore
│   │   ├── Offline and Restricted-Network Restore
│   │   └── Dependency Conflicts and Restore Diagnostics
│   │
│   ├── 16.09 BUILDING PROJECTS AND SOLUTIONS
│   │   ├── Project Builds and Solution Builds
│   │   ├── Debug and Release Configurations
│   │   ├── Selecting Framework and Runtime Targets
│   │   ├── Build Properties and Conditional Compilation
│   │   ├── Incremental Builds and Dependency Builds
│   │   ├── Skipping Restore when Restore Is Already Complete
│   │   ├── Output Directories and Artifact Layout
│   │   └── Compiler Errors, Warnings, and Build Logs
│   │
│   ├── 16.10 BUILDING DLLS AND EXECUTABLES
│   │   ├── Class-Library DLLs
│   │   ├── Executable Managed Assemblies
│   │   ├── Application Entry Points
│   │   ├── Native Apphost Executables
│   │   ├── Symbols and Companion Runtime Files
│   │   ├── Consuming a Library versus Launching an Application
│   │   └── Build Output versus Deployable Publish Output
│   │
│   ├── 16.11 RUNNING AND DEVELOPING APPLICATIONS
│   │   ├── Running a Selected Project
│   │   ├── Selecting Configuration and Framework
│   │   ├── Running without Rebuilding
│   │   ├── Application Arguments
│   │   ├── Launch Profiles and Profile Selection
│   │   ├── Running without a Launch Profile
│   │   ├── Running a Built Application DLL
│   │   ├── File-Based Applications Where Supported
│   │   └── File Watching, Automatic Restart, and Hot Reload
│   │
│   ├── 16.12 ENVIRONMENT-SPECIFIC EXECUTION
│   │   ├── Development, Staging, Production, and Custom Names
│   │   ├── Build Configuration versus Runtime Environment
│   │   ├── DOTNET_ENVIRONMENT and ASPNETCORE_ENVIRONMENT
│   │   ├── Environment Selection for Standard .NET Hosts
│   │   ├── Launch-Profile Environment Variables
│   │   ├── Terminal and Process-Level Environment Variables
│   │   ├── Running the Same Application DLL in Different Environments
│   │   └── Verifying the Effective Environment at Startup
│   │
│   ├── 16.13 TEST EXECUTION
│   │   ├── Running Tests for Projects and Solutions
│   │   ├── Test Discovery and Test Filtering
│   │   ├── Configuration and Framework Selection
│   │   ├── Test Adapters and Test Runner Selection
│   │   ├── VSTest and Microsoft.Testing.Platform Differences
│   │   ├── Result Files, Loggers, and Coverage Collection
│   │   ├── Run Settings and Test Environment Configuration
│   │   └── Test Failures, Crashes, Hangs, and CI Exit Codes
│   │
│   ├── 16.14 PUBLISHING APPLICATIONS
│   │   ├── Framework-Dependent Publishing
│   │   ├── Self-Contained Publishing
│   │   ├── Operating-System and Architecture Targets
│   │   ├── Single-File Publishing
│   │   ├── ReadyToRun Publishing
│   │   ├── Trimming and Native AOT Publishing
│   │   ├── Publish Profiles and Output Directories
│   │   ├── Container Publishing Where Supported
│   │   └── Deployment Models and Tradeoffs → Group 03
│   │
│   ├── 16.15 PACKING AND DISTRIBUTING LIBRARIES
│   │   ├── Creating NuGet Packages
│   │   ├── Package Identity, Version, and Metadata
│   │   ├── Symbols and Source Information
│   │   ├── Local Package Output and Validation
│   │   ├── Publishing to Package Feeds
│   │   └── Package Unlisting or Deletion According to Feed Behavior
│   │
│   ├── 16.16 TOOL MANAGEMENT
│   │   ├── Global Tools, Local Tools, and Tool-Path Installations
│   │   ├── Tool Manifests
│   │   ├── Installing a Specific Tool Version
│   │   ├── Listing, Restoring, and Running Tools
│   │   ├── Updating and Uninstalling Tools
│   │   ├── Tool Runtime Requirements
│   │   └── Reproducible Tool Versions for Teams and CI
│   │
│   ├── 16.17 EF CORE TOOLING SETUP
│   │   ├── EF Core CLI Tools versus Built-In SDK Commands
│   │   ├── Global and Local dotnet-ef Installation
│   │   ├── EF Tool, Runtime Package, and Provider Compatibility
│   │   ├── Design-Time Services and Required Packages
│   │   ├── Target Project versus Startup Project
│   │   ├── Selecting a DbContext
│   │   └── Design-Time DbContext Creation
│   │
│   ├── 16.18 DATABASE MIGRATION WORKFLOW
│   │   ├── Creating and Naming Migrations
│   │   ├── Migration Output Folders and Namespaces
│   │   ├── Listing Migrations
│   │   ├── Detecting Pending Model Changes
│   │   ├── Applying Migrations to a Database
│   │   ├── Updating to a Specific Migration
│   │   ├── Rolling Back to an Earlier Migration
│   │   ├── Removing the Latest Migration
│   │   └── Migration Files versus Database Migration History
│   │
│   ├── 16.19 DATABASE SCRIPTS, BUNDLES, AND SCAFFOLDING
│   │   ├── Generating Migration SQL Scripts
│   │   ├── Scripts between Selected Migration Versions
│   │   ├── Idempotent Scripts and Provider Support
│   │   ├── Creating and Executing Migration Bundles
│   │   ├── Scaffolding Models from an Existing Database
│   │   ├── Selecting Tables, Schemas, and Output Locations
│   │   ├── Inspecting DbContext Information
│   │   └── Database Deletion and Its Distinction from Migration Removal
│   │
│   ├── 16.20 ENVIRONMENT-SPECIFIC DATABASE OPERATIONS
│   │   ├── Development, Test, Staging, and Production Databases
│   │   ├── Passing Environment Selection to the Startup Application
│   │   ├── Design-Time Factories and Configuration Sources
│   │   ├── Selecting Connections without Embedding Secrets
│   │   ├── Verifying the Intended Database before Applying Changes
│   │   ├── Reviewed Scripts and Controlled Production Execution
│   │   └── Migration Design and Data Safety → EF Core Group
│   │
│   ├── 16.21 CONFIGURATION AND DEVELOPMENT UTILITIES
│   │   ├── User Secrets Initialization and Management
│   │   ├── Development HTTPS Certificates
│   │   ├── Certificate Trust and Cleanup
│   │   ├── Formatting Code and Verifying Formatting
│   │   ├── SDK Update Checks
│   │   └── Build-Server Inspection and Shutdown
│   │
│   ├── 16.22 NUGET SOURCE AND CACHE UTILITIES
│   │   ├── Adding, Listing, Updating, and Removing Sources
│   │   ├── Enabling and Disabling Sources
│   │   ├── Feed Credentials and Credential Providers
│   │   ├── Inspecting and Clearing Local Caches
│   │   ├── Package Signature Verification and Trust
│   │   └── Investigating Why a Dependency Is Present
│   │
│   ├── 16.23 CLEANUP, REMOVAL, AND PROJECT DELETION
│   │   ├── Cleaning Build Outputs
│   │   ├── Cleaning Different Build Configurations
│   │   ├── Removing Project References
│   │   ├── Removing a Project from a Solution
│   │   ├── Removing Packages, Tools, Templates, and Workloads
│   │   ├── Deleting Project Files through the Operating System
│   │   ├── Updating References and Automation after Deletion
│   │   └── Distinguishing Cleanup, Uninstallation, and Source Deletion
│   │
│   └── 16.24 CLI AUTOMATION AND TROUBLESHOOTING
│       ├── Repeatable Restore → Build → Test → Publish Workflows
│       ├── Shell Differences across Windows, Linux, and macOS
│       ├── Environment Variables and Secret Handling
│       ├── Exit-Code Propagation and Failure Handling
│       ├── Build and Restore Caching
│       ├── Diagnostic Logs and Binary Logs
│       ├── SDK-Specific Command and Option Changes
│       └── Reproducing CI Failures Locally
│
├── 17. PROJECT FILES
│   │
│   ├── 17.01 PROJECT FILE FOUNDATIONS
│   │   ├── .csproj, .fsproj, and .vbproj
│   │   ├── SDK-Style versus Legacy Project Formats
│   │   ├── XML Structure and the Project Element
│   │   ├── Microsoft.NET.Sdk and Application-Specific SDKs
│   │   ├── Implicit SDK Imports
│   │   └── Project Evaluation versus Application Execution
│   │
│   ├── 17.02 PROPERTIES AND ITEM GROUPS
│   │   ├── PropertyGroup and ItemGroup
│   │   ├── Properties as Named Build Values
│   │   ├── Items as Collections of Build Inputs
│   │   ├── Item Metadata
│   │   ├── Property Expansion and Item Expansion
│   │   └── Evaluation Order and Value Overrides
│   │
│   ├── 17.03 FRAMEWORKS AND OUTPUT TYPES
│   │   ├── TargetFramework and TargetFrameworks
│   │   ├── Platform-Specific Framework Targets
│   │   ├── OutputType and AssemblyName
│   │   ├── RootNamespace
│   │   ├── RuntimeIdentifier and RuntimeIdentifiers
│   │   ├── PlatformTarget and Architecture
│   │   └── Multi-Targeting and Conditional Dependencies
│   │
│   ├── 17.04 COMPILER AND LANGUAGE SETTINGS
│   │   ├── LangVersion
│   │   ├── Nullable and ImplicitUsings
│   │   ├── DefineConstants and Conditional Compilation
│   │   ├── AllowUnsafeBlocks
│   │   ├── Optimization and Overflow Checking
│   │   ├── Debug Symbols and Documentation Files
│   │   └── Warning Levels, Warning Policies, and Suppressions
│   │
│   ├── 17.05 REFERENCES AND DEPENDENCIES
│   │   ├── PackageReference
│   │   ├── ProjectReference
│   │   ├── FrameworkReference
│   │   ├── Direct Assembly References and Hint Paths
│   │   ├── IncludeAssets, ExcludeAssets, and PrivateAssets
│   │   ├── Analyzer and Source-Generator References
│   │   └── Central Package Management and Version Ownership
│   │
│   ├── 17.06 SOURCE FILES, CONTENT, AND RESOURCES
│   │   ├── Compile, Content, None, and EmbeddedResource Items
│   │   ├── Default File Inclusion and Glob Patterns
│   │   ├── Include, Update, and Remove
│   │   ├── Linked Files and Shared Source
│   │   ├── Generated Files and Build Actions
│   │   ├── CopyToOutputDirectory
│   │   └── CopyToPublishDirectory
│   │
│   ├── 17.07 BUILD CONFIGURATIONS AND CONDITIONS
│   │   ├── Debug, Release, and Custom Configurations
│   │   ├── Conditional Property Groups
│   │   ├── Conditional Item Groups
│   │   ├── Framework, Runtime, Platform, and OS Conditions
│   │   ├── Configuration-Specific Constants and Compiler Settings
│   │   └── Why a Configuration Name Does Not Select a Runtime Environment
│   │
│   ├── 17.08 APPSETTINGS AND RUNTIME CONFIGURATION
│   │   ├── appsettings.json
│   │   ├── appsettings.Development.json
│   │   ├── appsettings.Staging.json
│   │   ├── appsettings.Production.json
│   │   ├── Custom Environment-Specific Configuration Files
│   │   ├── Default Host Loading and Configuration Override Order
│   │   ├── Environment Variables and Command-Line Overrides
│   │   └── Custom File Names Requiring Explicit Configuration Setup
│   │
│   ├── 17.09 CONFIGURATION FILES DURING BUILD AND PUBLISH
│   │   ├── Including Configuration Files in Output
│   │   ├── Including or Excluding Files during Publishing
│   │   ├── Build-Time File Selection versus Runtime Configuration Loading
│   │   ├── Publishing One Artifact for Multiple Environments
│   │   ├── Configuration Injection during Deployment
│   │   ├── Case-Sensitive File Names and Environment Names
│   │   └── Keeping Secrets outside Source and Published Artifacts
│   │
│   ├── 17.10 LOCAL LAUNCH CONFIGURATION
│   │   ├── Properties/launchSettings.json
│   │   ├── Launch Profiles and Profile Names
│   │   ├── Environment Variables and Application Arguments
│   │   ├── URLs, Ports, and Development HTTPS
│   │   ├── IDE Launch Behavior versus CLI Launch Behavior
│   │   └── Why Published DLL Execution Does Not Use Launch Profiles
│   │
│   ├── 17.11 PUBLISH SETTINGS AND PROFILES
│   │   ├── Publish Profiles and .pubxml Files
│   │   ├── Publish Directory and Runtime Target
│   │   ├── SelfContained and UseAppHost
│   │   ├── PublishSingleFile and PublishReadyToRun
│   │   ├── PublishTrimmed and PublishAot
│   │   ├── Host-Specific Settings and EnvironmentName
│   │   └── Build Properties versus Deployed Process Configuration
│   │
│   ├── 17.12 PACKAGE AND VERSION METADATA
│   │   ├── Version and PackageVersion
│   │   ├── AssemblyVersion and FileVersion
│   │   ├── InformationalVersion
│   │   ├── PackageId, Authors, Description, and Repository Metadata
│   │   ├── License, README, and Package Assets
│   │   └── Symbol Packages and Source Link
│   │
│   └── 17.13 REPOSITORY-LEVEL CONFIGURATION
│       ├── global.json
│       ├── NuGet.Config
│       ├── Directory.Packages.props
│       ├── Directory.Build.props and Directory.Build.targets
│       ├── Directory.Build.rsp
│       ├── .editorconfig
│       ├── Local Tool Manifests
│       └── Separating Source, Tests, Tools, and Build Artifacts
│
└── 18. MSBUILD
    │
    ├── 18.01 MSBUILD FOUNDATIONS
    │   ├── MSBuild as a Build Engine
    │   ├── Relationship between dotnet CLI and MSBuild
    │   ├── Project Files, SDKs, Imports, Targets, and Tasks
    │   ├── Project Builds versus Solution Builds
    │   ├── .NET-Based versus .NET Framework-Based MSBuild
    │   └── Platform-Specific Task and Workload Requirements
    │
    ├── 18.02 EVALUATION AND EXECUTION
    │   ├── Project Evaluation Phase
    │   ├── Import Resolution and SDK Imports
    │   ├── Property, Item, and Metadata Evaluation
    │   ├── Target Execution Phase
    │   ├── Evaluation-Time versus Execution-Time Values
    │   └── Diagnosing Unexpected Build Behavior
    │
    ├── 18.03 PROPERTIES
    │   ├── Defining and Reading Properties
    │   ├── Reserved and Well-Known Properties
    │   ├── Environment Variables as Initial Build Properties
    │   ├── Global Properties Passed by the Caller
    │   ├── Conditions, Defaults, and Override Rules
    │   └── Property Functions
    │
    ├── 18.04 ITEMS AND METADATA
    │   ├── Item Lists and File Patterns
    │   ├── Include, Exclude, Remove, and Update
    │   ├── Custom and Well-Known Metadata
    │   ├── Item Definitions and Default Metadata
    │   ├── Item Transforms
    │   └── Qualified Metadata References
    │
    ├── 18.05 TARGETS AND BUILD ORDER
    │   ├── Defining Named Targets
    │   ├── DefaultTargets and InitialTargets
    │   ├── DependsOnTargets
    │   ├── BeforeTargets and AfterTargets
    │   ├── Target Conditions
    │   ├── Target Outputs and Returned Items
    │   └── Dependency Graphs and Execution Ordering
    │
    ├── 18.06 TASKS
    │   ├── Built-In Tasks
    │   ├── Task Parameters and Outputs
    │   ├── File Copying, Directory Creation, and File Generation
    │   ├── Executing External Processes
    │   ├── Message, Warning, and Error Reporting
    │   ├── Exit Codes and Failure Handling
    │   └── Custom Task Assemblies and UsingTask
    │
    ├── 18.07 CONDITIONS AND BATCHING
    │   ├── Boolean Conditions and String Comparisons
    │   ├── File and Directory Existence Checks
    │   ├── Configuration and Framework Conditions
    │   ├── Property and Item Functions
    │   ├── Task Batching
    │   └── Target Batching and Metadata-Driven Processing
    │
    ├── 18.08 INCREMENTAL AND PARALLEL BUILDS
    │   ├── Target Inputs and Outputs
    │   ├── Up-to-Date Checks and Skipped Work
    │   ├── Incremental Code and Resource Generation
    │   ├── Project Dependency Graphs
    │   ├── Parallel Project Builds
    │   ├── Shared Output Paths and Race Conditions
    │   └── Build Servers, Node Reuse, and Cache Invalidation
    │
    ├── 18.09 DIRECTORY-LEVEL CUSTOMIZATION
    │   ├── Directory.Build.props for Early Shared Defaults
    │   ├── Directory.Build.targets for Later Build Customization
    │   ├── Directory Discovery and Import Order
    │   ├── Nested Repository Configuration
    │   ├── Per-Project Overrides
    │   └── Explicitly Importing Parent-Level Configuration
    │
    ├── 18.10 CUSTOM BUILD AUTOMATION
    │   ├── Pre-Build and Post-Build Processing
    │   ├── Generating Source and Configuration Artifacts
    │   ├── Validating Required Properties and Files
    │   ├── Copying Content and Native Dependencies
    │   ├── Custom Packaging and Publish Steps
    │   ├── Cross-Platform Script and Path Handling
    │   └── Reliable Cleanup of Generated Outputs
    │
    ├── 18.11 BUILD DIAGNOSTICS
    │   ├── Console Verbosity and Diagnostic Logs
    │   ├── Binary Logs and Structured Log Inspection
    │   ├── Preprocessed Project Output
    │   ├── Inspecting Evaluated Properties and Items
    │   ├── Finding Import and Property-Override Sources
    │   ├── Diagnosing Slow Targets and Tasks
    │   └── Handling Sensitive Values in Build Logs
    │
    ├── 18.12 REPRODUCIBLE AND CI BUILDS
    │   ├── SDK and Dependency Version Control
    │   ├── Locked Restore and Consistent Inputs
    │   ├── Deterministic Compilation
    │   ├── Source Paths, Symbols, and Source Link
    │   ├── Build Metadata and Artifact Traceability
    │   ├── Clean-Agent Verification
    │   └── Separating Build, Test, Package, and Deployment Responsibilities
    │
    └── 18.13 PRACTICAL PROJECT-SYSTEM WORKFLOW
        ├── Create a Solution with an API, Library, and Test Project
        ├── Select SDK, Framework, Package, and Tool Versions
        ├── Configure Shared Build Rules and Project References
        ├── Restore, Build, Test, and Publish Reproducibly
        ├── Run One Published Application in Multiple Environments
        ├── Verify Appsettings Selection and Configuration Overrides
        ├── Generate and Review Database Migration Artifacts
        └── Diagnose a Build Failure and Safely Remove an Unused Project